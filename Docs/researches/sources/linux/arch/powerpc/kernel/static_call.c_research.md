# Research: sources/linux/arch/powerpc/kernel/static_call.c

## Purpose
Implements PowerPC text patching for Linux static calls, converting call sites and trampolines between nop/return0/direct branch/indirect trampoline forms at runtime.

## Important APIs/data structures
- `arch_static_call_transform(void *site, void *tramp, void *func, bool tail)`: sole architecture hook used by the generic static call subsystem.
- Patch helpers from `asm/text-patching.h`:
  `patch_instruction()`, `patch_branch()`, `patch_ulong()`, `is_offset_in_branch_range()`.
- PowerPC static call layout constants:
  `PPC_SCT_RET0`, `PPC_SCT_DATA`.

## Control flow
- Computes whether the target is `__static_call_return0`, whether a direct branch fits in range, and the trampoline and ret0 addresses.
- Under `text_mutex`, patches either:
  a tail-call site, a non-tail call site, or a trampoline body/data slot.
- Tail sites become `blr`, direct branch, ret0 branch, or trampoline branch.
- Non-tail sites become `nop`, `li r3,0`, linked direct branch, or linked trampoline branch.
- Trampolines store the full target address in data when the branch is out of range, then patch the first instruction to return, branch-to-ret0, branch direct, or fall through to an indirect path.
- Any patch failure panics immediately.

## Dependencies
- Generic static call core and `__static_call_return0`.
- PowerPC live text patching and branch encoding helpers.
- Global `text_mutex` serialization.

## Integration points
- Invoked by the generic static call framework when enabling, disabling, or retargeting static calls.
- Shares patching machinery with ftrace and other runtime text modification facilities.

## Risks
- Patch failures are fatal by design because partially updated call sites would corrupt kernel control flow.
- Correctness depends on branch range calculations and trampoline layout constants matching the assembly/static-call ABI.
- Text patching must stay serialized with other code modifiers via `text_mutex`.

## Test/build signals
- Build signals:
  very small architecture backend with no internal configuration branching.
- Runtime signals:
  panic message includes the function and trampoline symbol if patching fails.
- Useful validation:
  static call enable/disable/retarget tests for direct-range, out-of-range, null target, and return0 target cases.
