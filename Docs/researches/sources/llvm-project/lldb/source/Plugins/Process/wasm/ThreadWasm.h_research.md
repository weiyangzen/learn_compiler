# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/ThreadWasm.h

## Purpose
Declares the wasm thread subclass used by `ProcessWasm`.

## Important APIs and Data Structures
Declares `ThreadWasm : ThreadGDBRemote` with `GetWasmCallStack`, `CreateRegisterContextForFrame`, and protected `GetUnwinder` overrides.

## Control Flow
A wasm process creates these thread objects for remote TIDs. The thread supplies the wasm-specific unwinder and register contexts while inheriting most stop and thread behavior from `ThreadGDBRemote`.

## Dependencies
Depends on the gdb-remote thread base class and forward declarations available through LLDB process/thread headers.

## Integration Points
Integrates `ProcessWasm` with `UnwindWasm` and `RegisterContextWasm` at the thread layer. It is the type used by `ProcessWasm::CreateThread`.

## Risks
The class assumes its process is a `ProcessWasm`; incorrect construction would make the static casts in the implementation unsafe. Copying is disabled but not implemented in the header.

## Test/Build Signals
Build signals include successful override of gdb-remote thread hooks. Tests should construct a wasm process thread and verify unwinder and register contexts are wasm-specific.
