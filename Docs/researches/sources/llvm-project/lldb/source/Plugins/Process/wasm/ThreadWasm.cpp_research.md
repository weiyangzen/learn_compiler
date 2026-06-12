# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/ThreadWasm.cpp

## Purpose
Implements wasm thread unwinder selection, call-stack forwarding, and register-context creation.

## Important APIs and Data Structures
Key methods are `GetUnwinder`, `GetWasmCallStack`, and `CreateRegisterContextForFrame`.

## Control Flow
`GetUnwinder` lazily creates `UnwindWasm` after asserting a wasm32 target. `GetWasmCallStack` casts the process to `ProcessWasm` and forwards the current TID. `CreateRegisterContextForFrame` chooses frame index zero for the top frame, creates `RegisterContextWasm` with process register info for frame zero, and delegates nonzero frames to the unwinder.

## Dependencies
Depends on `ProcessWasm`, `RegisterContextWasm`, `UnwindWasm`, and `Target` architecture access.

## Integration Points
Serves as the bridge between generic gdb-remote thread management and wasm-specific stack/register interpretation.

## Risks
Static casts rely on `ProcessWasm::CreateThread` being the only construction path. Non-wasm architectures assert in unwinder creation. If process access fails, call-stack retrieval returns an error but register-context creation assumes a process exists.

## Test/Build Signals
Tests should validate frame-zero and nonzero register contexts, unwinder caching, architecture assertion behavior in debug builds, and error return for missing process during call-stack retrieval.
