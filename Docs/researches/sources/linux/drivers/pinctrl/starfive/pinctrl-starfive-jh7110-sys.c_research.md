# Research: sources/linux/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-sys.c

## Purpose
This file provides the System controller instance data and callbacks for the shared StarFive JH7110 pinctrl core. It covers the main 64 GPIOs plus SD0, GMAC1, and QSPI pads.

## Important APIs/Data Structures
`jh7110_sys_pins[]` lists 64 GPIO pads and additional fixed-function pads. `struct jh7110_func_sel` and `jh7110_sys_func_sel[]` describe per-pin function selector register offsets, shifts, and maximum valid function values. `struct jh7110_vin_group_sel` and `jh7110_sys_vin_group_sel[]` describe VIN group selection side effects for GPIO pins using function 2.

`jh7110_sys_irq_reg` defines the base offsets for the shared IRQ code. `jh7110_sys_pinctrl_info` passes all register bases, masks, counts, and callbacks to the core.

## Control Flow
The platform driver binds to `starfive,jh7110-sys-pinctrl` and delegates probe to `jh7110_pinctrl_probe()`. The shared core registers pinctrl, GPIO, IRQ, and PM support using the SYS metadata.

`jh7110_sys_set_one_pin_mux()` first programs GPIO muxing for GPIO pins with function 0, then writes a function selector through `jh7110_set_function()`. For GPIO pins using function 2, it also writes VIN group selection through `jh7110_set_vin_group()`.

Pad configuration base selection splits pads into two ranges: GPIO/SD0-like pads use `JH7110_SYS_GPO_PDA_0_74_CFG`, while QSPI-adjacent high pads use `JH7110_SYS_GPO_PDA_89_94_CFG`. The IRQ handler reads two 32-bit masked status registers and dispatches GPIOs 0-63. Hardware init masks, clears, and enables GPIO interrupts.

## Dependencies
The file depends on `pinctrl-starfive-jh7110.h`, the JH7110 DT binding constants, Linux pinctrl/gpio/platform/module APIs, and the shared core's interpretation of `struct jh7110_pinctrl_soc_info`.

## Integration Points
All runtime behavior flows through `pinctrl-starfive-jh7110.c`. This file supplies callback specialization for SYS-only mux registers, VIN routing, padcfg ranges, interrupt register banks, and saved register count. The shared PM ops save and restore `JH7110_SYS_REGS_NUM` registers.

## Risks
Function selector tables are sparse and manually keyed by pad constants. Missing entries silently skip function selection. `jh7110_set_function()` uses a two-bit mask even when `.max` allows value 3, so table shifts must match hardware fields exactly. VIN group routing only happens for GPIO pins and function 2. Padcfg base computation uses absolute pin ranges; mistakes can write pad configuration to the wrong block.

## Test/Build Signals
Build with `CONFIG_PINCTRL_STARFIVE_JH7110_SYS` and shared JH7110 core. Runtime tests should apply DT pinmux for GPIO function 0, alternate SYS functions, and VIN function 2. GPIO IRQ tests should cover pins in both 0-31 and 32-63 banks. Suspend/resume tests should verify restore of mux, GPIO, IRQ, and pad registers.
