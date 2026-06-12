# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh73a0.c

## Purpose

`pfc-sh73a0.c` describes the Renesas SH73A0 PFC hardware block for the shared `sh_pfc` pinctrl subsystem. It provides a complete SoC data set for GPIO pins, pin configuration capabilities, alternate-function marks, named pin groups, named pinctrl functions, PORTCR/MSEL register layouts, GPIO data registers, GPIO IRQ mappings, and a small SoC-specific regulator and bias integration.

Unlike the older SH7269/SH7720 descriptions in this group, this file uses the modern pinctrl group/function model. Consumers select named groups such as `sdhi0_data4`, `scifa2_data_1`, `lcd_data24`, or `msiof2_ss1_b`, and the common PFC core programs the corresponding PORT and module-select registers.

## Important APIs and Data Structures

- `CPU_ALL_PORT(fn, pfx, sfx)` and `CPU_ALL_NOGP(fn)` define the SH73A0 pin namespace. The GPIO-backed port range covers selected port numbers through 309, while the non-GPIO `A11` pin is declared with package coordinate `"F26"`.
- The main anonymous `enum` defines data, input, output, function, module-select, and public mark ranges. It includes generated `PORTx_DATA`, `PORTx_IN`, `PORTx_OUT`, `PORTx_FN_IN`, `PORTx_FN_OUT`, and `PORTx_FN0` through `PORTx_FN7` values plus `MSEL2CR`, `MSEL3CR`, and `MSEL4CR` selector bits.
- `pinmux_data[]` binds every public mark to the legal port function selectors and, where necessary, MSEL bits. It covers BSC, FSI, I2C, IrDA, KEYSC, LCD/LCD2, MMC, MSIOF, SCIFA/SCIFB, SDHI, TPU, USB VBUS, reset/debug pulls, and many alternate routes.
- Pin-configuration helper macros such as `SH73A0_PIN_I_PD()`, `SH73A0_PIN_IO_PU()`, and `SH73A0_PIN_O()` wrap `SH_PFC_PIN_CFG()` with input/output and pull-up/pull-down capability flags.
- `pinmux_pins[]` lists the SoC pins and records per-pin direction and bias capabilities. The final non-GPIO `A11` pin is present after `NOGP_ALL()`.
- Per-group `*_pins[]` and `*_mux[]` arrays describe actual pin numbers and mux marks for each named group. Bus-width helpers expose subsets such as LCD data 8/9/12/16/18/24, MMC data 1/4/8, SDHI data 1/4, and KEYSC input widths.
- `pinmux_groups[]` aggregates all groups with `SH_PFC_PIN_GROUP()` and `BUS_DATA_PIN_GROUP()`. It includes BSC, FSIA-FSID, I2C2/3, IrDA, KEYSC, LCD/LCD2, MMC0, MSIOF0-3, SCIFA0-7, SCIFB, SDHI0-2, TPU0-4, and USB.
- `*_groups[]` string arrays map group names to each function, and `pinmux_functions[]` publishes the corresponding function names through `SH_PFC_FUNCTION()`.
- `pinmux_config_regs[]` describes all PORTCR registers plus module-select registers `MSEL2CR`, `MSEL3CR`, and `MSEL4CR`. PORTCR entries use the `PORTCR()` helper; MSEL registers use variable register descriptors with explicit selector bits and reserved holes.
- `pinmux_data_regs[]` maps 32-bit GPIO data registers across the SH73A0 L, D, R, and U banks, including split ranges such as `PORTL031_000DR`, `PORTD063_032DR`, `PORTR223_192DR`, and `PORTU287_256DR`.
- `pinmux_irqs[]` maps IRQ0 through IRQ31 to GPIO pin numbers, with IRQ9 allowing two candidate pins.
- The VCCQ MC0 regulator block defines `sh73a0_vccq_mc0_*()` operations, a `regulator_desc`, consumer supplies for SDHI0, and init data allowing status changes.
- `sh73a0_pfc_ops` wires SoC-specific init and bias behavior: `.init = sh73a0_pinmux_soc_init`, `.get_bias = rmobile_pinmux_get_bias`, `.set_bias = rmobile_pinmux_set_bias`, and `.pin_to_portcr = sh73a0_pin_to_portcr`.
- `sh73a0_pinmux_info` exports the complete SoC descriptor named `"sh73a0_pfc"`.

## Control Flow

The primary muxing path is table-driven:

1. The common PFC driver receives `sh73a0_pinmux_info` and calls `sh73a0_pfc_ops.init`.
2. `sh73a0_pinmux_soc_init()` registers the fixed-voltage-style `vccq_mc0` regulator with the PFC device as driver data.
3. The common driver registers pins from `pinmux_pins[]`, groups from `pinmux_groups[]`, functions from `pinmux_functions[]`, GPIO data registers, and IRQ mappings.
4. A pinctrl consumer requests a named function and group. The core resolves the function to a `*_groups[]` string list, resolves the selected string to a `struct sh_pfc_pin_group`, and programs the marks from that group's mux array.
5. For each mux mark, the core validates `pinmux_data[]` and writes the required PORTCR function selector and MSEL bits through `pinmux_config_regs[]`.
6. GPIO reads and writes use `pinmux_data_regs[]`.
7. IRQ-capable GPIO lookup uses `pinmux_irqs[]`.
8. Bias requests call the R-Mobile helpers and use `sh73a0_pin_to_portcr()` to translate a pin number into its PORTCR offset.
9. The regulator enable/disable callbacks read-modify-write bit 28 at `pfc->windows[1].virt + 4` under `pfc->lock`; `is_enabled` reads the same bit, and `get_voltage` reports `3300000`.

## Dependencies

- Includes `<linux/io.h>` for `ioread32()` and `iowrite32()` in the regulator callbacks.
- Includes `<linux/kernel.h>`, `<linux/module.h>`, `<linux/slab.h>`, `<linux/pinctrl/pinconf-generic.h>`, `<linux/regulator/driver.h>`, and `<linux/regulator/machine.h>`.
- Includes local `"sh_pfc.h"` for generated port macros, pin/group/function structures, mux table macros, register descriptors, IRQ descriptors, `struct sh_pfc`, and R-Mobile bias helper declarations.
- Depends on the Linux regulator framework for `devm_regulator_register()`, `struct regulator_ops`, consumer supplies, and regulator init constraints.
- Depends on the common PFC core for pin registration, group/function lookup, mux programming, GPIO data access, IRQ mapping, locking discipline, and bias operations.

## Integration Points

- `sh73a0_pinmux_info` is the file's exported SoC contract. It supplies `.ops`, pin/group/function tables, config/data registers, pinmux data, and GPIO IRQ mappings to the common PFC driver.
- Device-tree or board pinctrl states consume the exact group and function strings declared here. Names such as `bsc_data_0_7`, `lcd2_data24`, `mmc0_data8_1`, `msiof2r_txd`, `scifb_ctrl_1`, and `usb_vbus` are integration ABI.
- SDHI0 voltage switching integrates through the local `vccq_mc0` regulator. The consumer supplies target both legacy `"sh_mobile_sdhi.0"` and device-tree-style `"ee100000.sdhi"` consumers using supply name `"vqmmc"`.
- Bias integration depends on the `pinmux_pins[]` capability flags and the `sh73a0_pin_to_portcr()` offset calculation matching the PORTCR register layout.
- IRQ integration maps GPIO pins to IRQ0-IRQ31. IRQ9's two-pin mapping must remain consistent with the hardware's alternate routing.
- MSEL-controlled alternatives are embedded in the mux data, so selecting a group can change both PORT function fields and global module-select bits.

## Risks

- The file has many parallel declarations: enum marks, `pinmux_data[]`, per-group pins, per-group mux arrays, group tables, function group-name lists, and register descriptors. A mismatch can compile while breaking a runtime pinctrl state.
- MSEL bits are global selectors. A wrong or missing `MSEL2CR`, `MSEL3CR`, or `MSEL4CR` constraint can route a peripheral to the wrong pads even when the selected group name is correct.
- Bus-width helper groups depend on array ordering. LCD, LCD2, MMC0, SDHI, and KEYSC subset groups are vulnerable to off-by-one pin or mux ordering errors.
- Bias support depends on `sh73a0_portcr_offsets[]` indexing `pin >> 5`. Invalid pin numbers or mismatched offsets could target the wrong PORTCR address.
- The VCCQ MC0 regulator assumes `pfc->windows[1].virt + 4` is mapped and that bit 28 controls the regulator. Window-order or register-layout changes elsewhere would affect this callback.
- Regulator callbacks use the shared PFC spinlock. Any future code touching the same register must use compatible locking to avoid lost read-modify-write updates.
- Function and group strings are external ABI for pinctrl users and should not be renamed casually.

## Test and Build Signals

- A kernel build with SH73A0 PFC enabled should catch missing group arrays, undefined marks, invalid `SH_PFC_FUNCTION()` references, malformed PORTCR/MSEL descriptors, and regulator API type errors.
- Runtime probe should register a pinctrl device named `sh73a0_pfc`, expose the expected groups/functions, populate GPIO IRQ mappings, and successfully register the `vccq_mc0` regulator.
- Pinctrl smoke tests should request representative groups for BSC, LCD/LCD2, MMC0, SDHI0-2, SCIFA/SCIFB, MSIOF, I2C, KEYSC, TPU, and USB VBUS.
- GPIO tests should exercise pins across L, D, R, and U data-register banks, including high-numbered ports near 288-309.
- Pinconf tests should verify pull-up/pull-down behavior only on pins whose `SH73A0_PIN_*` descriptors advertise the corresponding capability.
- Regulator tests should toggle the SDHI0 `"vqmmc"` supply and verify bit 28 changes consistently while `is_enabled` reports the same state.
