# Research: sources/linux/arch/powerpc/kernel/switch.S

## Purpose
Implements the low-level PowerPC task context switch path and related branch-cache/SLB maintenance routines used during scheduling.

## Important APIs/data structures
- `flush_branch_caches`: optional runtime-patched routine to flush link stack and count cache on affected PPC64 CPUs.
- `pin_stack_slb`: Book3S hash-MMU helper that bolts the destination stack’s SLB entry before stack switch.
- `_switch`: architecture task switch entry point used by scheduler code.
- Macros:
  `do_switch_32`, `do_switch_64`, `STOP_STREAMS`, `FLUSH_COUNT_CACHE`, `SAVE_NVGPRS`, `REST_NVGPRS`.

## Control flow
- `_switch` creates a switch frame on the old task’s stack, saves nonvolatile GPRs, CR, and return address, and stores the old kernel stack pointer into the old `thread_struct`.
- 32-bit path updates SPRG thread state and stack pointer directly.
- 64-bit path loads the new kernel stack pointer, performs KUAP checks, optionally flushes branch caches and user streams, updates PACA current/canary/ksave, optionally pins the new stack SLB, then starts using the new stack.
- The common epilogue restores CR, nonvolatile GPRs, LR, pops the switch frame, and returns the previous `task_struct *` in `r3`.
- `flush_branch_caches` itself is heavily patch-site driven: it can return early after link-stack flush or continue through a count-cache flushing sequence depending on runtime feature patches.

## Dependencies
- Scheduler switch conventions and `thread_struct`/PACA offsets from generated asm offsets.
- Runtime patching sites from `asm/code-patching-asm.h`.
- MMU feature fixups and hash-MMU SLB shadow data on PPC64.
- KUAP checks and optional stack protector canary handling.

## Integration points
- Called from scheduler core as the architecture switch primitive.
- Interacts with PACA current task tracking, stack save areas, MMU stack mapping, and branch predictor mitigation infrastructure.

## Risks
- Extremely ordering-sensitive assembly shared with fork/resume assumptions; comments note that changes must stay aligned with `copy_thread()`.
- Incorrect SLB handling would fault on the new stack during switch.
- Context-switch path is part of MMIO ordering guarantees on SMP, so removing barriers or required operations could break device-visible ordering.

## Test/build signals
- Build signals:
  strong configuration branching across PPC32/PPC64, hash MMU, stack protector, and CPU feature patch sites.
- Useful validation:
  heavy scheduler churn, context-switch stress under PPC64 hash MMU, branch cache mitigation-enabled systems, and objtool/stack validation for the switch frame layout.
