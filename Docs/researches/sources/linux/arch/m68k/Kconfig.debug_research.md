# Research: sources/linux/arch/m68k/Kconfig.debug

## Purpose
Collects m68k-specific debugging and profiling options, especially for early boot diagnostics and non-MMU ColdFire development.

## Important APIs/Data Structures
Defines `BOOTPARAM`, `BOOTPARAM_STRING`, `EARLY_PRINTK`, `FULLDEBUG`, `HIGHPROFILE`, and `BDM_DISABLE`.

## Control Flow
This fragment only influences build-time feature selection. Depending on MMU state and CPU family, it exposes additional debugging controls that later change compiler flags, early console behavior, or platform startup code.

## Dependencies
Depends on `MMU_MOTOROLA` for `EARLY_PRINTK` and on `COLDFIRE` for profiling and BDM options.

## Integration Points
Interacts with the top-level arch Makefile and with early-console/platform code elsewhere in the m68k tree. For this subset, it mainly describes surrounding debug infrastructure rather than directly driving one listed file.

## Risks
Debug options can change timing-sensitive boot behavior and code generation. Because some options only appear on non-MMU builds, regressions can hide in rarely tested embedded configurations.

## Test/Build Signals
Signals are menu visibility, debug-symbol presence, and early console output on supported systems. There are no dedicated self-tests in this fragment.
