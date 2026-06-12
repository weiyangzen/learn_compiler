# Research: sources/linux/arch/arm/mach-omap2/clockdomains7xx_data.c

## Purpose
This auto-generated DRA7xx data file describes the SoC clockdomain topology used by the OMAP clockdomain framework. It encodes static wakeup and sleep dependencies, names each clockdomain, binds each one to PRCM partition and instance offsets, and registers the complete table during early DRA7xx initialization.

## Important APIs/Data Structures
`struct clkdm_dep` arrays such as `dsp1_wkup_sleep_deps` and `dma_wkup_sleep_deps` capture inter-domain dependency graphs by name. `struct clockdomain` instances such as `mpu0_7xx_clkdm`, `l3init_7xx_clkdm`, and `wkupaon_7xx_clkdm` hold powerdomain names, PRCM partition IDs, CM instance offsets, clockdomain offsets, dependency bits, dependency tables, and capability flags like `CLKDM_CAN_HWSUP_SWSUP`. `clockdomains_dra7xx[]` is the registration list consumed by the generic clockdomain layer. The public entry point is `dra7xx_clockdomains_init()`.

## Control Flow
There is no runtime algorithm beyond initialization. The file first declares dependency lists, then defines one `struct clockdomain` per DRA7xx clockdomain, then groups them into `clockdomains_dra7xx[]`. `dra7xx_clockdomains_init()` installs `omap4_clkdm_operations`, registers the table with `clkdm_register_clkdms()`, and finalizes setup with `clkdm_complete_init()`.

## Dependencies
The file depends on `clockdomain.h` for framework types and registration helpers, `cm1_7xx.h` and `cm2_7xx.h` for instance and clockdomain offsets, `cm-regbits-7xx.h` for `STATDEP` bit positions, and `prm7xx.h`, `prcm44xx.h`, and `prcm_mpu7xx.h` for partition IDs and PRCM constants. The generated data assumes those headers stay aligned with DRA7xx TRM register layout.

## Integration Points
The registered objects are consumed by the generic clockdomain core and by `omap4_clkdm_operations` in `cminst44xx.c`. Other OMAP power-management code refers to clockdomains by the `.name` strings defined here, so naming consistency is part of the integration contract. The dependency bit assignments also have to match the CM static dependency registers exposed by the PRCM headers.

## Risks
This file is almost entirely declarative, so the main risk is silent misdescription rather than local control-flow bugs. A wrong `.dep_bit`, `.cm_inst`, or dependency array can cause incorrect idle behavior, stuck wake dependencies, or domains that never transition. Because the file is generated, hand edits can also drift away from the source hardware database and be overwritten later.

## Test/Build Signals
There are no unit tests in the file. Build-time confidence comes from successful compilation against the DRA7xx PRCM headers and from symbol resolution for `omap4_clkdm_operations` and the clockdomain registration APIs. Runtime signals are successful boot on DRA7xx, correct clockdomain registration, and stable suspend/idle transitions without unexpected dependency stalls.
