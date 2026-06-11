# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CallingConvLower.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CallingConvLower.h`
- Purpose: core calling-convention lowering API for assigning arguments/returns to registers, stack slots, or target-defined pending locations.
- Important symbols: `CCValAssign` with `LocInfo` and `std::variant` storage, `ForwardedRegister`, `CCAssignFn`, `CCCustomFn`, and the large stateful allocator `CCState`.
- Dependencies: `Register`, `TargetCallingConv`, IR calling-conv enums, alignment utilities, `MVT`, machine-function context, and ISD arg metadata.
- Integration role: central target-independent framework used by backends’ calling-convention assignment functions for formals, returns, calls, varargs, byval handling, musttail forwarding, and compatibility checks.
- Risks: correctness depends on disciplined use of `MarkAllocated`/`MarkUnallocated`, shadow registers, negative stack offsets, byval bookkeeping, and pending locs. `CCValAssign` can represent an unresolved “pending” location with target-dependent `ExtraInfo`, so misuse can silently break lowering contracts.
- Study notes: `AnalyzeArgumentsSecondPass` is notable for explicitly re-running assignment with `SecArgPass` and then stable-merging locs by original value number. `CCState` is the main file to study for ABI mechanics.
