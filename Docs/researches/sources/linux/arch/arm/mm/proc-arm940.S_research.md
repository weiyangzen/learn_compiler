# Research: sources/linux/arch/arm/mm/proc-arm940.S

## Purpose
Implements a noMMU/MPU support path for ARM940T, using protection areas instead of page tables and keeping most MMU-oriented hooks as stubs.

## Important APIs/Data Structures
- Real hooks: `cpu_arm940_proc_fin`, `cpu_arm940_reset`, cache maintenance routines, and `__arm940_setup`.
- Stub hooks: `cpu_arm940_proc_init` and `cpu_arm940_switch_mm`.
- `define_processor_functions arm940, dabort=nommu_early_abort, pabort=legacy_pabort, nommu=1`.
- `__arm940_proc_info` declares the nommu processor model.

## Control Flow
- `__arm940_setup()` invalidates caches, disables unused data and instruction areas, configures default/RAM/flash areas, applies cacheability and access permissions, and returns the control value enabling MPU and caches.
- Cache-range operations either flush all or walk segment/entry indices depending on build mode.
- `switch_mm` is a no-op because there is no page-table context switching in this configuration.

## Dependencies
- Shared macro helpers, especially `pr_val` for computing area-register size encodings.
- Build-time DRAM/flash size and base constants.

## Integration Points
- Used from noMMU ARM bring-up paths where the generic processor layer still expects a processor-function table.
- Leaves MMU/user/TLB helper slots empty and only supplies a cache model table.

## Risks
- MPU region programming is entirely derived from configured platform constants; errors there directly break memory visibility.
- The mix of separate instruction/data area programming is easy to regress if copied without understanding ARM940 protection-unit semantics.

## Test/Build Signals
- Meaningful only in noMMU ARM940 builds.
- Runtime validation is successful boot, correct RAM/flash accessibility, and stable cache behavior.
