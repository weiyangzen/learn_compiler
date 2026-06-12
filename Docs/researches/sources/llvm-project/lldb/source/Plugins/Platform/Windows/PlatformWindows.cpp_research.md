# Research: sources/llvm-project/lldb/source/Plugins/Platform/Windows/PlatformWindows.cpp

## Purpose
Implements LLDB's Windows platform plugin, covering host/remote plugin registration, remote connection forwarding through the remote-windows platform, Windows dynamic-library loading/unloading helpers, and process launch/attach selection for Windows targets.

## Important APIs/data structures
`PlatformWindows`, `RemoteAwarePlatform`, `CreateInstance`, `Initialize`, `Terminate`, `ConnectRemote`, `DoLoadImage`, `UnloadImage`, `DebugProcess`, `Attach`, `GetSoftwareBreakpointTrapOpcode`, `MakeLoadImageUtilityFunction`, and `EvaluateLoaderExpression`.

## Control flow
Initialization registers host and remote platform factories. Instance creation accepts Windows triples and initializes supported architectures. Remote connection methods delegate to the remote platform. Image loading builds and runs a target-side utility function around `LoadLibraryW` and optional DLL search-path handling; unloading evaluates a target expression around `FreeLibrary`. Debug and attach set an appropriate process plugin when one is not already selected, then defer to the base platform machinery.

## Dependencies
Depends on LLDB platform, target, process, utility-function, expression-evaluation, module, and architecture APIs plus Windows ABI assumptions for `LoadLibraryW`, `FreeLibrary`, `SetDllDirectoryW`, UTF-16 paths, and software breakpoint opcodes.

## Integration points
Bridges target/platform commands to Windows process plugins and to remote platform forwarding. It also links LLDB's generic `target modules load/unload` workflow to Windows loader APIs executed inside the inferior.

## Risks
Loader-expression failures can leave DLL search state changed or report only expression-level errors. Architecture filtering must stay aligned with Windows triples. Breakpoint opcode and pointer-size assumptions are target-visible, and remote forwarding failures can make Windows debugging appear unsupported.

## Test/build signals
Build signals are compilation of the Windows platform plugin and successful plugin registration. Runtime signals include `platform select remote-windows`, remote connect/disconnect behavior, Windows launch/attach, and DLL load/unload tests that validate the returned image token.
