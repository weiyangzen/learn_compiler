# Research: sources/linux/drivers/misc/lkdtm/kstack_erase.c

## Purpose
This LKDTM category verifies kernel stack erasure support by checking that unused portions of the current task stack are filled with `KSTACK_ERASE_POISON`.

## Important APIs/Data Structures
The key routine is `check_stackleak_irqoff()`, marked `noinstr` under `CONFIG_KSTACK_ERASE`. It uses `task_stack_page(current)`, `stackleak_task_low_bound()`, `stackleak_task_high_bound()`, `current_stack_pointer`, `current->lowest_stack`, and `stackleak_find_top_of_poison()`.

## Control Flow
`lkdtm_KSTACK_ERASE()` disables local interrupts, calls the noinstr scanner, and restores interrupts. The scanner validates current and lowest stack pointers against task stack bounds, computes an aligned untracked range, finds the top of poison, then walks down toward the stack low boundary looking for non-poison words. It delays logging until instrumentation is explicitly re-enabled to avoid perturbing stack state.

## Dependencies
It depends on `CONFIG_KSTACK_ERASE` and architecture support through `CONFIG_HAVE_ARCH_KSTACK_ERASE`. Without full support it emits an XFAIL message rather than scanning.

## Integration Points
`stackleak_crashtypes` is registered with LKDTM core, making `KSTACK_ERASE` available from debugfs and module-triggered crashpoints.

## Risks
The test relies on stable stack usage while interrupts and instrumentation are constrained. Compiler frame layout and noinstr rules matter; unexpected calls before the final logging could corrupt the evidence.

## Test/Build Signals
An `OK` line means the remaining task stack was poisoned as expected. `FAIL` indicates invalid stack bounds or non-poison data below the poison boundary. XFAIL indicates missing stack erase support or disabled config.
