# Research: sources/llvm-project/lldb/source/Target/RegisterContextUnwind.cpp

## Purpose
`RegisterContextUnwind.cpp` implements register recovery for non-live stack frames during LLDB unwinding. It chooses unwind plans, computes CFA/AFA and PC state, locates saved registers, reads/writes recovered register values, handles trap/debugger frames, and falls back when primary unwind plans fail.

## Important APIs and Data Structures
- `RegisterContextUnwind` derives from `RegisterContext` and represents one frame in an `UnwindLLDB` stack walk.
- Frame state includes `m_frame_type`, `m_cfa`, `m_afa`, `m_start_pc`, `m_current_pc`, current offsets, symbol context, frame number, and a cache of concrete register locations.
- Unwind plans are held as `m_fast_unwind_plan_sp`, `m_full_unwind_plan_sp`, and `m_fallback_unwind_plan_sp`.
- `InitializeZerothFrame` seeds the live frame from the thread register context.
- `InitializeNonZerothFrame` recovers caller frames from the next frame's saved register locations.
- `GetFastUnwindPlanForFrame` and `GetFullUnwindPlanForFrame` choose plans from function unwinders, EH frame, ARM exidx, object-file unwind info, platform trap-handler plans, dynamic-loader preferences, language runtimes, and ABI defaults.
- `GetAbstractRegisterLocation` converts `UnwindPlan::Row::AbstractRegisterLocation` into the rule used to find a caller register.
- `SavedLocationForRegister` caches and converts abstract rules into `UnwindLLDB::ConcreteRegisterLocation`.
- `ReadRegister`, `WriteRegister`, `ReadGPRValue`, `ReadPC`, and `GetCFA` expose recovered frame state to callers.

## Control Flow
Construction clears the incoming symbol context and dispatches to zeroth or non-zeroth initialization. The zeroth frame reads the live PC, lets the ABI fix code addresses, resolves symbol context, classifies trap handlers, and obtains fast/full unwind plans. Non-zeroth initialization validates the next frame, recovers PC/SP/FP through `ReadGPRValue`, handles impossible PCs and non-executable regions, resolves module/symbol context, computes offsets, reads CFA/AFA from the active unwind row, checks for looping stacks, and marks the frame valid, skipped, trap, debugger, or invalid.

When a register is requested, frame zero delegates directly to the live register context. Other frames ask `UnwindLLDB` to search lower frames for the saved location, then `ReadRegisterValueFromRegisterLocation` reads from a live register, another recovered register, a register-plus-offset expression, inferred value, or process memory. Plan selection prefers fast unwind when safe, full call-site/non-call-site unwind where valid, trap-handler/platform plans when needed, dynamic-loader-mandated EH info, and ABI architecture defaults as a final fallback. Fallback switching compares old and new caller PC/CFA/AFA values before adopting a different plan.

## Dependencies
- `UnwindLLDB`, `UnwindPlan`, `FuncUnwinders`, `CallFrameInfo`, `DWARFCallFrameInfo`, and `ArmUnwindInfo` provide unwind mechanics and data.
- `Thread`, `Process`, `Target`, `ABI`, `DynamicLoader`, `LanguageRuntime`, `Platform`, and architecture plugins influence plan selection and address validation.
- `Module`, `ObjectFile`, `SymbolContext`, `Function`, `Symbol`, and `SymbolFile` provide symbol/function bounds and parameter stack size hints.
- `RegisterNumber`, `RegisterInfo`, `RegisterValue`, and process memory helpers provide register identity and value transfer.

## Integration Points
- `StackFrame` obtains register contexts for historical frames through thread/unwind code backed by this class.
- Language runtimes can insert async/logical frames and make a frame behave like frame zero.
- Platform and architecture plugins can override trap-handler and architecture-specific unwind behavior.
- Dynamic loaders can force EH/object-file unwind info to be preferred for hand-written or special code.
- ABI plugins validate CFA, fix code addresses, supply default unwind plans, and provide fallback register locations.

## Risks
- This file encodes many architecture/runtime heuristics; small changes can break stack walking for signal handlers, hand-written assembly, frameless functions, or async frames.
- PC backup-by-one and `BehavesLikeZerothFrame` decisions directly affect symbol lookup and unwind row validity.
- Fallback plans are deliberately conservative; adopting or rejecting them incorrectly can either stop a valid walk or continue with fabricated frames.
- Register-location recursion can loop or read stale values if `UnwindLLDB` search bounds or cache invalidation are wrong.
- CFA validation is ABI-dependent; missing ABI plugins reduce protection against bogus stacks.

## Test/Build Signals
- Build coverage must include unwind, symbol, ABI, platform, language runtime, and architecture plugin interfaces.
- Regression tests should cover frame zero, normal caller frames, frameless functions, first-instruction stops, non-call-site stops, trap/signal frames, null/bad function pointer PCs, and stripped/no-module PCs.
- Register tests should verify saved-in-memory, saved-in-register, same-register, inferred, volatile, and register-plus-offset locations.
- Fallback tests should exercise instruction-emulation unwind failure and ensure compiler-sourced unwind plans do not fall back to weaker defaults unnecessarily.
