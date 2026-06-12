# Research: sources/llvm-project/lldb/source/Target/UnwindLLDB.cpp

## Purpose
`UnwindLLDB.cpp` implements LLDB's stack unwinder for a thread. It lazily constructs frame cursors, creates `RegisterContextUnwind` objects, validates CFA and PC values through the ABI, uses fallback unwind plans, detects cycles and excessive depth, and serves frame info/register contexts to the stack-frame layer.

## Important APIs and data structures
- `UnwindLLDB` derives from `Unwind` and stores `m_frames`, `m_candidate_frame`, `m_unwind_complete`, and user-specified trap handler function names.
- Each `Cursor` stores a CFA, start PC, symbol context, and `RegisterContextLLDBSP`.
- `AddFirstFrame()`, `GetOneMoreFrame()`, and `AddOneMoreFrame()` implement lazy frame discovery.
- `DoGetFrameInfoAtIndex()` returns CFA, PC, and `behaves_like_zeroth_frame`.
- `DoCreateRegisterContextForFrame()` returns the live register context for frame zero or an unwind register context for older frames.
- `SearchForSavedLocationForRegister()` walks lower frames to find concrete saved-register locations.

## Control flow
Construction records trap handler names from the target. Frame counting starts with `AddFirstFrame()` and repeatedly calls `AddOneMoreFrame()` until no more frames can be produced. `GetOneMoreFrame()` builds a `RegisterContextUnwind` from the previous cursor and rejects it when the context is invalid, CFA is unavailable or invalid, PC is unavailable or invalid, maximum depth is exceeded, or the new frame repeats the previous PC/CFA. At many failure points it first tries fallback unwind plans on the current or previous register context. `AddOneMoreFrame()` stages a candidate frame and probes one frame beyond it; when that probe fails, it may retry using a fallback unwind plan before accepting the best candidate. Frame-info and register-context queries lazily unwind until the requested index exists or unwinding completes.

## Dependencies
The implementation depends on `Module`, `FuncUnwinders`, `Function`, `UnwindPlan`, `ABI`, `Process`, `RegisterContext`, `RegisterContextUnwind`, `Target`, `Thread`, `Args`, `ConstString`, and LLDB unwind logging.

## Integration points
The thread stack-frame list calls into this unwinder for frame count, CFA/PC pairs, and register contexts. `RegisterContextUnwind` supplies frame-specific register recovery and fallback plan switching. ABI plugins validate call-frame and code addresses. Target settings supply trap-handler names and maximum backtrace depth.

## Risks
Unwinding correctness depends on unwind-plan quality and ABI validation. The fallback strategy is defensive but complex: updating a previous frame's register context also requires updating its cached CFA. Extremely deep recursion is capped by `GetMaxBacktraceDepth()` to avoid runaway unwinds. Trap handler frames are intentionally exempt from some address validity checks, which is necessary but can admit otherwise suspicious PCs.

## Test/build signals
Tests should cover normal frame walking, fallback unwind plan recovery, invalid CFA/PC rejection, trap-handler frames, cycle detection, maximum-depth limits, frame-zero behavior, register-context creation, and saved-register searches through register-to-register rules. Build coverage requires Target, Symbol, ABI, and register-context unwind components.
