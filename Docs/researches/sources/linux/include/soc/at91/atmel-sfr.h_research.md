# Research: sources/linux/include/soc/at91/atmel-sfr.h

## Purpose
Defines Atmel Special Function Register offsets and field masks used for board-level configuration such as EBI/DDR behavior, USB OHCI/UTMI controls, light sleep, I2S clocking, and write protection.

## Important APIs/Data Structures
The header provides register offsets including `AT91_SFR_DDRCFG`, `AT91_SFR_CCFG_EBICSA`, OHCI interrupt registers, UTMI trim/swap registers, light sleep, I2S clock select, and WPMR. Field macros include EBI chip-select assignment, bus pull-up/down and drive controls, NAND-on-D16, DDR multiport enable, OHCI resume/suspend bits, UTMI frequency and port swap masks, light-sleep memory power gating, and write-protect key masks.

## Control Flow
Platform code writes SFR fields during initialization or low-power entry, often through syscon/regmap access. USB code can configure suspend/resume behavior, memory code can set DDR/EBI options, and power-management code can select light-sleep power-gating behavior.

## Dependencies
Uses `BIT()` and `GENMASK()` macros but declares no includes, so users must include Linux bit helpers before this header or through surrounding code.

## Integration Points
Integrated with AT91 syscon users, USB host setup, DDR/EBI configuration, pin/peripheral routing, and suspend/resume flows. It often pairs with device-tree syscon references for register access.

## Risks
Many fields are global SoC configuration knobs; writing the wrong bit can reroute memory, USB, or low-power behavior for the whole system. Some offsets alias by SoC function (`DDRCFG` and `CCFG_EBICSA`), so callers must know the target hardware. Write-protect fields require precise key handling.

## Test/Build Signals
Build signals are successful AT91 platform/syscon users compiling. Runtime signals include correct EBI/NAND/DDR setup, USB suspend/resume behavior, light sleep entry/exit, and absence of write-protect violations or unintended pin swaps.
