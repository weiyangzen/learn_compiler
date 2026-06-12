# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/UnwindWasm.h

## Purpose
Declares the wasm unwinder that obtains frame PCs from the runtime rather than from native stack memory.

## Important APIs and Data Structures
Declares `UnwindWasm : Unwind` with `DoClear`, `DoGetFrameCount`, `DoGetFrameInfoAtIndex`, and `DoCreateRegisterContextForFrame`. It stores cached frame PCs in `m_frames` and an unwind-complete flag.

## Control Flow
The unwinder lazily fetches a complete list of wasm frame PCs, answers frame-info requests from that cache, and creates wasm register contexts for individual frames.

## Dependencies
Depends on `RegisterContext`, `Unwind`, and `<vector>`.

## Integration Points
Integrates wasm runtime call-stack data into LLDB's stack-frame fetch machinery. `ThreadWasm` owns it through the base thread unwinder slot.

## Risks
The declared CFA model is minimal and frame PCs are trusted from the runtime packet. A stale cache must be cleared through `DoClear` whenever thread/process state changes.

## Test/Build Signals
Build signals include override compatibility with `Unwind`. Tests should cover clear/reset, empty call stacks, frame info for out-of-range indices, and register context creation for cached frames.
