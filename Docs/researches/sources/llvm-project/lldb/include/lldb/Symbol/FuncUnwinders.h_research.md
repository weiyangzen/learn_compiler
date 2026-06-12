# Research: sources/llvm-project/lldb/include/lldb/Symbol/FuncUnwinders.h

## Purpose
Declares per-function cached unwind-plan selection and augmentation logic.

## Important APIs/Data Structures
`FuncUnwinders` stores an `UnwindTable`, function address/ranges, multiple cached `UnwindPlan` shared pointers for assembly, object-file, EH-frame, debug-frame, compact-unwind, ARM unwind, symbol-file, and architecture-default sources, augmented variants, lazy comparison flags, a mutex, and unwind assembly profiler. Public APIs return unwind plans at call sites, non-call sites, fast unwind, architecture defaults, and function start/containment information.

## Control Flow
Unwind clients ask for the best plan for a frame context. The object lazily queries available sources, caches plans, augments them with architecture/thread data when needed, and compares initial PC handling across plans to choose reliable fallbacks.

## Dependencies
Depends on address ranges, private enumerations, mutex/vector storage, and forward-declared unwind-table/thread/target types.

## Integration Points
Integrated by `UnwindTable` and stack unwinding as the per-function hub for all unwind information sources.

## Risks
Plan selection order and augmentation are correctness-critical. Lazy caches must be protected by the mutex and invalidated only when safe. Comparing plans for identical initial PC locations can affect whether LLDB unwinds through prologues or call sites correctly.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
