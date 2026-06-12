# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/Host.mm

## Purpose
Implements macOS/iOS host services for LLDB: system logging, bundle executable resolution, external editor/URL opening, process discovery, process launch, shell argument expansion, and child-process monitoring.

## Important APIs/Data Structures
- Public `Host` methods include `SystemLog`, `GetBundleDirectory`, `ResolveExecutableInBundle`, `OpenFileInExternalEditor`, `OpenURL`, `IsInteractiveGraphicSession`, `GetEnvironment`, `FindProcessesImpl`, `GetProcessInfo`, `LaunchProcess`, `ShellExpandArguments`, and `StartMonitoringChildProcess`.
- Launch helpers support AppleScript Terminal launch, privileged XPC launch, and `posix_spawn` launch.
- `ProcessLaunchInfo`, `FileAction`, `ProcessInstanceInfo`, `CFC*` wrappers, XPC dictionaries, Authorization Services, and dispatch sources are central structures.

## Control Flow
Process discovery reads kernel process tables with `sysctl`, skips LLDB/kernel/zombie/traced/exiting processes, collects CPU type, arguments, environment, and user/group fields, then applies match criteria. Launch first resolves the executable, optionally launches in Terminal via AppleScript and a Unix-socket PID handshake, otherwise chooses XPC for non-root LLDB launching root processes or `posix_spawn` for normal launches. The spawn path builds attributes, signal masks, debug/ASLR/process-group flags, TCC responsibility disclaimers, optional memory-tagging and architecture preferences, file actions, environment, and thread-local cwd before calling `posix_spawnp`. Child monitoring uses a dispatch proc source and `waitpid` before invoking the callback.

## Dependencies
Depends on Apple frameworks/APIs: CoreFoundation, Foundation, LaunchServices, Security/Authorization, XPC, audit sessions, libproc, os_log, dispatch, and Darwin `posix_spawn` extensions. Also depends on LLDB Host, FileSystem, ProcessLaunchInfo, ThreadLauncher, StructuredData, logging, and CFC wrappers.

## Integration Points
This is the macOS backend for LLDB process launch/attach support, GUI editor integration, Terminal launch, root debugging authorization, environment capture, and child reaping.

## Risks
The file is highly OS-version sensitive and uses private or dynamically resolved APIs. AppleScript command construction and shell quoting are security-sensitive. Authorization/XPC state is global. Thread-local cwd must be restored after spawn. Process enumeration races with process exit and permission changes.

## Test/Build Signals
Signals include macOS Objective-C++ build success, process launch tests for normal/debug/ASLR/file-action paths, root-launch authorization behavior where available, Terminal launch tests, external editor/URL smoke tests, process list filtering, shell expansion via `lldb-argdumper`, and child monitor callback delivery.
