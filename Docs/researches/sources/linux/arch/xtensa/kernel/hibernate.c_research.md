# Research: sources/linux/arch/xtensa/kernel/hibernate.c

## Purpose
- Provides the small Xtensa hibernation hooks for excluding the `__nosave` region and preserving processor state around suspend.

## Important APIs/Data Structures
- `pfn_is_nosave()`, `save_processor_state()`, and `restore_processor_state()`.

## Control Flow
- `pfn_is_nosave()` computes PFN bounds from the linker-provided `__nosave_begin` / `__nosave_end` symbols.
- `save_processor_state()` asserts the system is effectively single-CPU for hibernation and flushes/releases all live coprocessor state when configured; `restore_processor_state()` is currently a no-op placeholder.

## Dependencies
- Depends on `linux/suspend.h`, MM address translation helpers, and coprocessor support.

## Integration Points
- Called by the generic hibernation core and pairs with assembly resume/save code in `entry.S` when hibernation is enabled.

## Risks
- Even though the file is short, missed coprocessor flushing or wrong no-save bounds can corrupt resumed kernel state.

## Test/Build Signals
- Build signal is successful linkage when `CONFIG_HIBERNATION` is enabled.
- Runtime signals are correct image exclusion for no-save PFNs and hibernation that resumes with clean coprocessor state.
