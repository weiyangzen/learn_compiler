# Research: sources/llvm-project/lldb/include/lldb/Target/UnwindLLDB.h

## Purpose

`UnwindLLDB.h` declares LLDB's concrete unwinder, which lazily builds stack frames, tracks register contexts per frame, and searches saved register locations across unwind frames.

## Important APIs and Data Structures

- `UnwindLLDB` derives from `Unwind`.
- `RegisterSearchResult` distinguishes found, not found, and volatile-register cases.
- `ConcreteRegisterLocation` describes concrete saved-register locations: not saved, target memory, another register, register plus offset, host memory, inferred value, or live frame-0 register.
- `Cursor` stores frame start PC, CFA, symbol context, and `RegisterContextUnwind`.
- Main overrides are `DoClear()`, `DoGetFrameCount()`, `DoGetFrameInfoAtIndex()`, and `DoCreateRegisterContextForFrame()`.
- Helpers include `GetRegisterContextForFrameNum()`, `SearchForSavedLocationForRegister()`, `GetOneMoreFrame()`, and `AddOneMoreFrame()`.

## Control Flow

The unwinder lazily appends `Cursor` objects as frames are requested. Frame 0 is added first, later frames are derived from prior `RegisterContextUnwind` state and ABI/unwind-plan data. Saved-register lookup walks older frame contexts to locate where a register value is preserved.

## Dependencies

The header depends on function unwinders, symbol contexts, unwind plans, register contexts, `Unwind`, `ConstString`, ABI, architecture hooks, stack frames, and vectors/shared pointers.

## Integration Points

It is used by thread stack-frame lists and register context creation. Friends `RegisterContextUnwind` and `ArchitectureArm` access protected internals for frame reconstruction and architecture-specific behavior.

## Risks

Lazy frame construction must distinguish incomplete unwinds from true end-of-stack. Concrete register locations must match ABI volatility and unwind-plan semantics. Trap-handler function name caching must stay thread-local and setting-aware.

## Test/Build Signals

Signals include accurate frame counts under lazy expansion, valid CFA/PC pairs, correct register recovery from memory/register/inferred locations, fallback unwind-plan use for invalid first-frame plans, and stable behavior through trap handlers.
