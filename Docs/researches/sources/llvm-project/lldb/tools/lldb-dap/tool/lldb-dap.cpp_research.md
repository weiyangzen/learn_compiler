# Research: sources/llvm-project/lldb/tools/lldb-dap/tool/lldb-dap.cpp

## Purpose
Implements the native LLDB Debug Adapter Protocol executable entry point, covering stdio DAP mode, socket/server mode, run-in-terminal launching, process listing, client launching, logging, and LLDB initialization.

## Important APIs/Data Structures
Important APIs include `LLDBDAPOptTable`, `DAP`, `Transport`, `DAPSessionManager`, `ClientLauncher`, `RunInTerminalLauncherCommChannel`, `MainLoop`, `Socket`, `NativeFile`, `SBDebugger`, `SBPlatform`, `MemoryMonitor`, and helper functions such as `GetProcessArray`, `LaunchRunInTerminalTarget`, `validateConnection`, `serveConnection`, `SetupIORedirection`, and `DuplicateFileDescriptor`.

## Control Flow
`main` initializes LLVM, parses options, handles help/version/Python/client/process-list fast paths, validates REPL mode, handles `--launch-target` by coordinating with the adapter and execing/spawning the debuggee, sets connection timeout state, optionally waits for a debugger, opens `LLDBDAP_LOG`, initializes LLDB, starts a memory monitor, collects pre-init commands, then either serves socket clients or creates stdio transport and runs `dap.Loop()`. Server mode accepts clients in a main loop, starts a thread per connection, registers sessions globally, and disconnects all sessions on shutdown.

## Dependencies
Depends on LLDB public SB API, LLDB host primitives, LLVM option/json/support libraries, lldb-dap support classes, OS sockets/files/process APIs, and Windows-specific Python/runtime process launch helpers.

## Integration Points
This is the bridge among the VS Code extension, DAP protocol handlers, LLDB core, and terminal-launch flow. Its CLI options are generated from `Options.td`; its server-mode behavior is exposed by extension settings like `serverMode` and `connectionTimeout`; its process listing supports process-pick UI.

## Risks
Risks include platform-specific IO and process handling, detached client threads in server mode, timeout races guarded by mutexes, stdout/stderr redirection errors, Windows text/binary mode differences, Linux ptrace permissions for run-in-terminal, and JSON/process-list failures on remote platforms. Early exits must terminate LLDB only after initialization.

## Test/Build Signals
Build signal is the `lldb-dap` target. Test signals include DAP integration tests, run-in-terminal tests, `LLDB_DAP_TEST_STDOUT_STDERR_REDIRECTION`, `--list-processes` output validation, `--connection` server-mode smoke tests, and Windows `--check-python`.
