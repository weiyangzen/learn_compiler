# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/UnwindWasm.cpp

## Purpose
Implements wasm unwinding by asking the wasm process for a remote call-stack packet and creating register contexts per frame.

## Important APIs and Data Structures
Key APIs are `DoGetFrameCount`, `DoGetFrameInfoAtIndex`, and `DoCreateRegisterContextForFrame`. It uses `m_frames` as a vector of PC values from `ThreadWasm::GetWasmCallStack`.

## Control Flow
Frame count is fetched once unless cleared. The implementation asks the thread for wasm call-stack PCs, logs and returns zero on error, and caches the result. Frame info sets `behaves_like_zeroth_frame` for index zero, uses CFA zero, and returns the cached PC. Register context creation checks the frame index, casts to gdb-remote/wasm types, and creates `RegisterContextWasm` for that frame.

## Dependencies
Depends on `ThreadGDBRemote`, `ProcessWasm`, `RegisterContextWasm`, `ThreadWasm`, and LLDB unwind logging.

## Integration Points
Connects wasm remote stack packets to LLDB's generic unwinder and register context creation for backtraces.

## Risks
If runtime call-stack data is stale or malformed, LLDB shows no frames or wrong PCs. CFA is always zero, which is acceptable for wasm runtime-provided frames but not a native unwind model. Static casts assume wasm process/thread ownership.

## Test/Build Signals
Tests should simulate successful and failed call-stack packets, repeated frame-count calls, `DoClear`, frame-zero behavior, out-of-range frame info, and register context creation for nonzero frames.
