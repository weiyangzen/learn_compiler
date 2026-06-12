# Research: sources/linux/drivers/pinctrl/renesas/pfc-r8a779g0.c

## Purpose

`pfc-r8a779g0.c` describes the Renesas R-Car R8A779G0 pin function controller hardware to the shared Renesas `sh_pfc` pinctrl driver. It exports the SoC descriptor `r8a779g0_pinmux_info`, named `"r8a779g0_pfc"`, and supplies the data needed to mux pins, configure drive strength, configure pull-up/down bias, and locate IO-voltage/POC control registers.

Compared with smaller R-Car PFC tables, this file covers a broad peripheral set and nine GPIO banks: GP0 through GP8, with split macro declarations for banks that have non-contiguous electrical capabilities. GP0, GP1, GP3, and GP8 include 1.8/3.3 V IO-voltage capability in the GPIO declarations. Non-GPIO VDDQ pins for AVB0, AVB1, AVB2, and TSN0 are modeled separately with 1.8/2.5 V IO-voltage capability.

## Important APIs/Data Structures

- `CPU_ALL_GP(fn, sfx)` declares all GPIO-capable pins and their configuration flags through `PORT_GP_CFG_*` helpers.
- `CPU_ALL_NOGP(fn)` declares `VDDQ_AVB0`, `VDDQ_AVB1`, `VDDQ_AVB2`, and `VDDQ_TSN0` as non-GPIO pins for IO-voltage handling.
- GPSR macros (`GPSR0_*` through `GPSR8_*`) define the primary GPIO/function-selectable pin inventory.
- IPSR macros (`IP*SR*_*`) enumerate alternate functions for each selector field. These alternatives include serial, CAN FD, Ethernet, storage, timer, PWM, audio, and QSPI/RPC functions.
- `PINMUX_GPSR`, `PINMUX_IPSR`, `PINMUX_MOD_SELS`, and `PINMUX_PHYS` are reused with different `F_()`/`FM()` definitions to generate IDs, marks, and register contents.
- The main enum creates data IDs, function IDs, and mark IDs consumed by the shared pinmux engine.
- `pinmux_data[]` binds GPIO functions and peripheral marks to required selector IDs. It includes direct GPSR/IPSR mappings and explicit mappings for physical I2C pins.
- `pinmux_pins[]` is generated from all declared GPIO pins.
- `pinmux_groups[]` exposes named pin groups for audio clocks, AVB, CAN FD, HSCIF/SCIF, I2C, external interrupts, MMC, MSIOF, PCIe, PWM, QSPI, SSI, TPU, and TSN0.
- `pinmux_functions[]` maps user-visible function names to their group arrays.
- `pinmux_config_regs[]` describes GPSR and IPSR register fields. Register addresses are split across `0xE605....` and `0xE606....` ranges.
- `pinmux_drive_regs[]` maps each supported pin to a drive-strength field, with many 3-bit fields and 2-bit fields for QSPI/RPC-style pins.
- `pinmux_ioctrl_regs[]` defines POC registers for banks 0, 1, 3, 4, 5, 6, 7, and 8.
- `pinmux_bias_regs[]` maps PUEN/PUD registers to pins across banks 0 through 8.
- `r8a779g0_pin_ops` wires SoC-specific POC lookup to generic Renesas bias handlers.

## Control Flow

The file is data-driven. It has no probe or interrupt flow of its own. The common Renesas PFC driver consumes `r8a779g0_pinmux_info` and performs all runtime pinctrl operations.

Build-time generation proceeds as follows:

1. GPIO, IPSR, and optional physical-function macros define pins and mux alternatives.
2. The enum expands those macros into function and mark IDs.
3. `pinmux_data[]` maps marks to the selectors needed to program GPSR/IPSR fields.
4. Per-peripheral pin arrays and mux arrays define selectable groups.
5. `pinmux_groups[]` aggregates the groups, while group-name arrays and `pinmux_functions[]` publish the function API.
6. Config, drive, IO-control, and bias tables give the shared driver concrete register offsets and field layouts.

At runtime, a pinctrl request selects a function/group. The common driver resolves the group to physical pins and marks, applies GPSR/IPSR selector values from `pinmux_data[]` and `pinmux_config_regs[]`, then applies requested drive strength, bias, or IO-voltage settings using the electrical tables. `r8a779g0_pin_to_pocctrl()` is called for POC-capable pins and returns the POC register address plus bit number, or `-EINVAL` for unsupported pins.

## Dependencies

The source includes `<linux/errno.h>`, `<linux/io.h>`, `<linux/kernel.h>`, and `"sh_pfc.h"`. It depends heavily on Renesas PFC macros and types from `sh_pfc.h`, including `struct sh_pfc_soc_info`, `struct sh_pfc_soc_operations`, `struct sh_pfc_pin_group`, `struct sh_pfc_function`, `struct pinmux_cfg_reg`, `struct pinmux_drive_reg`, `struct pinmux_bias_reg`, `struct pinmux_ioctrl_reg`, `RCAR_GP_PIN`, `PINMUX_*`, `SH_PFC_PIN_GROUP`, `BUS_DATA_PIN_GROUP`, `SH_PFC_FUNCTION`, `PORT_GP_CFG_*`, and `SH_PFC_PIN_CFG_*`.

The only executable helper in this file is `r8a779g0_pin_to_pocctrl()`, which uses `-EINVAL` from `<linux/errno.h>`. Bias operations are delegated to shared callbacks `rcar_pinmux_get_bias` and `rcar_pinmux_set_bias`.

## Integration Points

The key integration object is:

```c
const struct sh_pfc_soc_info r8a779g0_pinmux_info
```

It supplies `.ops = &r8a779g0_pin_ops`, `.unlock_reg = 0x1ff`, pin/function ID bounds, pin inventory, groups, functions, config registers, drive registers, bias registers, IO-control registers, and pinmux data.

Published function families include `audio_clk`, `avb0`, `avb1`, `avb2`, `canfd0` through `canfd7`, `can_clk`, `hscif0` through `hscif3`, `i2c0` through `i2c5`, `intc_ex`, `mmc`, `msiof0` through `msiof5`, `pcie`, `pwm0` through `pwm9`, `qspi0`, `qspi1`, `scif0`, `scif1`, `scif3`, `scif4`, `scif_clk`, `scif_clk2`, `ssi`, `tpu`, and `tsn0`.

`r8a779g0_pin_to_pocctrl()` maps POC-capable pins as follows: GP0 pins 0-18 to POC0, GP1 pins 0-22 to POC1, GP3 pins 0-12 to POC3, `PIN_VDDQ_TSN0` to POC4 bit 0, `PIN_VDDQ_AVB2` to POC5 bit 0, `PIN_VDDQ_AVB1` to POC6 bit 0, `PIN_VDDQ_AVB0` to POC7 bit 0, and GP8 pins 0-13 to POC8. Other pins return `-EINVAL`.

## Risks

- The file is dominated by macro-generated tables. Incorrect macro entries can silently affect enum generation, mark generation, group definitions, and register programming at the same time.
- Several peripherals have A/B or multi-instance alternatives, including HSCIF1/HSCIF3, SCIF1/SCIF3, CANFD5, IRQ0-IRQ4, PWM1/PWM3, TPU outputs, and timer clock inputs. A board description must use the exact intended group name.
- The POC helper covers only selected GPIO ranges and VDDQ pseudo-pins. Some pins with drive/bias entries intentionally have no POC mapping.
- Register address ranges are split between `0xE605...` and `0xE606...`; copy-paste errors across banks would compile but program the wrong PFC block.
- QSPI/RPC drive fields use narrower 2-bit widths in places while most other pins use 3-bit fields. Treating all drive controls uniformly would be wrong.
- Bias tables contain explicit `SH_PFC_PIN_NONE` holes. Missing or shifted entries could expose bias controls on the wrong pin.

## Test/Build Signals

Compile-time coverage should catch missing symbols from macro expansion, invalid struct initialization, or duplicate enum identifiers, but it cannot prove the hardware tables are correct. There are no local unit tests in this file.

Useful validation signals are:

- Kernel build coverage for the Renesas pinctrl driver with the R8A779G0 PFC data included.
- Boot-time binding of the common PFC driver to `"r8a779g0_pfc"`.
- Pinctrl debugfs showing the expected groups and functions, especially the large AVB/CANFD/MSIOF/PWM/TSN set.
- Device-tree pinctrl tests for representative group variants, including HSCIF/SCIF A/B alternatives, CANFD5 A/B alternatives, MMC bus widths, QSPI data widths, AVB RGMII groups, and TSN0 RGMII.
- Electrical validation of drive strength, pull-up/down, and POC/IO-voltage handling on GP0, GP1, GP3, GP8, and the VDDQ AVB/TSN pseudo-pins.
