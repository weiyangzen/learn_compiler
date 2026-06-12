# Research: sources/llvm-project/lldb/include/lldb/Target/Platform.h

## Purpose
`Platform.h` defines LLDB's broad platform plugin abstraction. Platforms describe host/remote capabilities for executable and symbol resolution, module caching, launching, attaching, process listing, remote files, shell commands, architectures, OS/SDK metadata, trap opcodes, signals, queue names, image loading, crash information, and platform selection.

## Important APIs/Data Structures
`PlatformProperties` exposes global module-cache settings. `MmapArgList` is a small vector of mmap arguments, and `MmapFlags` defines private/anonymous flags. `Platform` derives from `PluginInterface` and owns host/remote state such as working directory, hostname, OS version, system architecture, SDK root/build, transfer options, trap handlers, `ModuleCache`, and locate-module callback.

Major APIs include `GetHostPlatform`, `Create`, `GetAugmentedArchSpec`, `ResolveExecutable`, `ResolveSymbolFile`, `GetFileWithUUID`, scripting-resource discovery, `GetSharedModule`, remote connect/disconnect, `GetSupportedArchitectures`, trap opcode helpers, `LaunchProcess`, `ShellExpandArguments`, `KillProcess`, `DebugProcess`, `ConnectProcess`, `Attach`, process enumeration/info, SDK resolution, module exclusion, remote file operations, `Install`, `RunShellCommand`, rsync/SSH settings, Unix signals, queue lookup, trap handler unwind plans, image load/unload, crash information, platform binary setup, siginfo support, startup commands, safe auto-load paths, and module cache helpers.

`PlatformList` stores available platforms and selected platform. Option groups model rsync, SSH, and cache command options.

## Control Flow
Debugger startup initializes and selects a host platform. Targets ask a platform to augment architecture triples, resolve executables/symbols, and provide supported architectures. Debugging flows through launch/attach/connect APIs. Module loading uses `GetSharedModule`, optional locate callbacks, cache lookups, and download hooks. Remote file/shell operations route through platform virtuals. Trap handler names are lazily calculated before unwinding consumers query them.

## Dependencies
The header depends on plugin/user settings infrastructure, host file APIs, interpreter options, script interpreter, stop info, architecture/file/structured-data utilities, timeouts, unimplemented errors, user id resolution, Xcode SDK support, LLDB public/private declarations, and LLVM error/version helpers.

## Integration Points
`Platform` integrates with `Debugger`, `Target`, `Process`, `Module`, `ModuleCache`, breakpoints, launch/attach flows, source auto-loading, SDK discovery, remote transport, Unix signals, expression memory mapping, dynamic loader platform-binary setup, and command option parsing.

## Risks
The interface is wide and many defaults are host-oriented; remote platforms must override all operations whose default would incorrectly touch the local host. Module cache correctness depends on UUID/path/hostname separation. Auto-loaded script discovery must honor trust and safe-path policy. Launch/debug/attach flows can create targets or processes, so error propagation and ownership must be precise.

## Test/Build Signals
Tests should cover host platform selection, architecture compatibility, executable/symbol resolution, module cache hits and downloads, launch/debug/attach/connect paths, process listing, remote file read/write/install, shell command output/status, trap opcode sizing, trap handler lists, SDK path resolution, safe auto-load behavior, and option group parsing.
