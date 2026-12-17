## Summary
I found  a Command Injection in SteelSeries GG v122.0.0 on Windows. The issue lies in the handling of the custom ssgg:// protocol, where a crafted deep link inject additional commands into the Windows command shell

## Command Injection via `ssgg://` Protocol Handler

SteelSeries GG register a custom protocol handler that allows websites and application to launch the client using ssgg:// links.

When the application is not running in the background, incoming deep links are passed to `winConf.launch`, which executes a command through `cmd.exe`

```
javascript
// resources/app.asar/main/index.js
n.deeplinkUrl && (s += ` -deepLink ${n.deeplinkUrl}`);
child_process.spawn("cmd", ["/c", "start", '""', `"${a.target}"`, s], {
  detached: true,
  windowsVerbatimArguments: true
});
```

The problem is the combination of `windowsVerbatimArguments: true` and passing input controlled by user to `cmd.exe` without proper escaping. This allows execute additional commands.

```
<a href="ssgg://test&cmd.exe,/k,echo,STEELSERIES_POC">
  Click here
</a>
```

After clicking the link and confirming the browser prompt, `cmd.exe` opens a new window displaying STEELSERIES_POC

### Timeline
- October 23, 2026 - Found and reported to GN
- November 18, 2026 - Fix released
- December 16, 2026 - Public disclosure
