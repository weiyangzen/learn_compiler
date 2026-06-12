# Research: sources/linux/arch/arm/mach-omap2/clockdomains2xxx_3xxx_data.c

## Purpose
Provides common OMAP2/3 clockdomain data shared across multiple SoCs, including reusable wakeup dependency arrays and the implicit wakeup clockdomain definition.

## Important APIs/data structures
- Shared dependency arrays `gfx_24xx_wkdeps[]` and `dsp_24xx_wkdeps[]`.
- `wkup_common_clkdm`: implicit wakeup clockdomain bound to `wkup_pwrdm` with `CLKDM_ACTIVE_WITH_MPU`.

## Control flow
This file contributes static data only. Other SoC-specific init files import these definitions and register them via the generic clockdomain core.

## Dependencies
Depends on `clockdomain.h` plus PRM/CM register-bit headers for dep-bit values. It assumes the matching powerdomain names exist elsewhere.

## Integration points
Used directly by the 2420, 2430, and 3xxx clockdomain data files. It centralizes shared topology elements so those files do not duplicate them.

## Risks
As with other static dependency tables, missing or wrong dep-bit semantics would misprogram wake paths. The file comments explicitly note that hardware-fixed dependencies are still not modeled.

## Test/build signals
Compilation and successful symbol resolution into the per-SoC data files are the build signals. Runtime behavior is only visible through the consumers that register these structures.
