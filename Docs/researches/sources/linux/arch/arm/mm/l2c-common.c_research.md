# Research: sources/linux/arch/arm/mm/l2c-common.c

## Purpose
- Exports a minimal shared outer-cache disable helper for L2C-based ARM systems.

## Important APIs/Data Structures
- `outer_disable(void)`.
- Uses the global `outer_cache` operations vector and a `BUG_ON` sanity check.

## Control Flow
- `outer_disable` first asserts the disable callback exists, then executes it on each CPU with `on_each_cpu` so the outer cache controller is disabled coherently across the system.

## Dependencies
- Includes `asm/outercache.h` for the outer-cache ops table and `linux/smp.h` for cross-CPU execution.
- Uses `BUG_ON` from `linux/bug.h`.

## Integration Points
- Supports suspend/resume, reboot, or cache-controller management paths that need a common architecture helper.
- Pairs conceptually with resume code such as `l2c-l2x0-resume.S`.

## Risks
- Even though it is tiny, this function changes shared cache-controller state system-wide and must only run when higher layers can tolerate the resulting ordering/performance impact.
- Missing callback initialization becomes a hard BUG rather than a soft failure.

## Test/Build Signals
- Runtime issues show up during power-management or reboot flows on platforms using an outer cache controller.
