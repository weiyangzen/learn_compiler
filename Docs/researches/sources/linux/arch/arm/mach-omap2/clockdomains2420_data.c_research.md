# Research: sources/linux/arch/arm/mach-omap2/clockdomains2420_data.c

## Purpose
Declares OMAP2420-specific clockdomain objects and wakeup dependency tables, then registers them with the clockdomain core during init.

## Important APIs/data structures
- Wakeup dependency arrays `mpu_2420_wkdeps[]` and `core_2420_wkdeps[]`.
- Static `struct clockdomain` instances for `mpu_clkdm`, `iva1_clkdm`, `dsp_clkdm`, `gfx_clkdm`, `core_l3_clkdm`, `core_l4_clkdm`, and `dss_clkdm`.
- `clockdomains_omap242x[]` registration list and `omap242x_clockdomains_init()`.

## Control flow
At init, `omap242x_clockdomains_init()` checks `cpu_is_omap242x()`, registers OMAP2 clockdomain ops, registers the OMAP2420 clockdomain table, and finalizes initialization through `clkdm_complete_init()`.

## Dependencies
Depends on `clockdomain.h`, OMAP2/3 PRM/CM register-bit headers, the shared `wkup_common_clkdm`, and the generic OMAP2 clockdomain ops implementation.

## Integration points
Supplies the SoC-specific static data consumed by `clockdomain.c`. The dep tables reference shared/common domains and encode which domains can be woken in hardware.

## Risks
Comments note incomplete modeling of fixed hardware dependencies and lack of programmable sleep dependencies on 24xx. The correctness of dep-bit assignments is essential because the framework uses them to program PM_WKDEP registers.

## Test/build signals
Initialization is gated by CPU detection. Runtime validation is indirect through correct low-power and wakeup behavior on OMAP2420 systems. Compilation also checks that referenced shared symbols exist.
