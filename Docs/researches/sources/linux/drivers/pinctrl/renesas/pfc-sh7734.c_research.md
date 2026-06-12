# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7734.c

## Purpose

`pfc-sh7734.c` is the SH7734 processor PFC hardware description for the shared Renesas SuperH pinctrl/pinmux framework. It differs from the older SH772x files by using generated general-purpose banks `GP_0_*` through `GP_5_*`, 32-bit GPSR/IPSR/MOD_SEL registers, and explicit GPIO in/out/data bank registers.

The file covers external bus signals, SD/MMC, NAND/FLCTL, RSPI/QSPI, SCIF/HSCIF-style serial routes, LCD/DU, video input, Ethernet/RMII/ET0, CAN, audio/SSI, HSPI, HIF, IEBUS, IRQ, USB over-current, I2C-style pins, and miscellaneous clock/status signals.

## Important APIs/Data Structures

- `CPU_ALL_GP(fn, sfx)` expands all SH7734 GPIO banks: five 32-pin banks and one 12-pin bank.
- `_GP_DATA`, `_GP_INOUTSEL`, `_GP_INDT`, `GP_INOUTSEL(bank)`, and `GP_INDT(bank)` adapt generic `PORT_GP_*` macros into SH7734 data, direction, and input-data register tables.
- The anonymous `enum` defines data, input, output, function, and mark ranges. It starts with `GP_ALL(DATA/IN/OUT/FN)` generated tokens, then adds function-selector tokens for GPSR, IPSR0-11, and MOD_SEL1/2 fields.
- `static const u16 pinmux_data[]` begins with `PINMUX_DATA_GP_ALL()` for every GPIO and then uses `PINMUX_SINGLE`, `PINMUX_IPSR_GPSR`, and `PINMUX_IPSR_MSEL` to map function marks to GPSR/IPSR and mode-selection dependencies.
- `static const struct sh_pfc_pin pinmux_pins[]` uses `PINMUX_GPIO_GP_ALL()` rather than hand-listing each pin.
- `static const struct pinmux_func pinmux_func_gpios[]` exports all alternate function names with `GPIO_FN(...)`, organized by IPSR register ranges rather than by user-facing peripheral block.
- `static const struct pinmux_cfg_reg pinmux_config_regs[]` defines 32-bit `GPSR0` through `GPSR5`, `IPSR0` through `IPSR11`, `MOD_SEL1`, `MOD_SEL2`, and GPIO direction registers `INOUTSEL0` through `INOUTSEL5`.
- `static const struct pinmux_data_reg pinmux_data_regs[]` maps `INDT0` through `INDT5` for GPIO data access.
- `const struct sh_pfc_soc_info sh7734_pinmux_info` exports the SoC table and includes `.unlock_reg = 0xFFFC0000`.

## Control Flow

This file has static initialization only. Runtime behavior is driven by the common PFC core. A requested function is resolved from `pinmux_func_gpios` to a mark, then `pinmux_data` identifies whether it is a single GPSR function, an IPSR-selected function, or an IPSR function that also requires a MOD_SEL value. The core then programs the GPSR, IPSR, MOD_SEL, and INOUTSEL registers described in `pinmux_config_regs`.

GPIO direction and data flow are bank-based. `INOUTSEL0` through `INOUTSEL5` choose input/output state, while `INDT0` through `INDT5` provide GPIO data bits. Bank 5 is only partially populated, so both configuration and data tables use variable-width or zero-filled layouts for reserved high bits.

## Dependencies

- Includes `<linux/kernel.h>` for kernel helpers such as `ARRAY_SIZE`.
- Includes `<cpu/sh7734.h>` for SH7734 CPU/platform definitions.
- Includes `"sh_pfc.h"` for generated GP macros, `PINMUX_IPSR_*` helpers, register descriptor macros, and PFC structure definitions.
- Depends on the shared Renesas/SuperH PFC core to interpret GPSR/IPSR/MOD_SEL relationships and to honor the unlock register before writing protected PFC registers.

## Integration Points

- `sh7734_pinmux_info.name` is `"sh7734_pfc"`.
- `.unlock_reg = 0xFFFC0000` tells the common core that protected register writes require the SH7734 unlock mechanism.
- `.pins` and `.nr_pins` expose the generated `GP_*` GPIO namespace.
- `.func_gpios` exports alternate functions including bus, display, video, storage, serial, Ethernet, CAN, audio, HSPI, and HIF routes.
- `.cfg_regs` binds the function-selection model to `GPSR*`, `IPSR*`, `MOD_SEL*`, and `INOUTSEL*` MMIO addresses.
- `.data_regs` binds GPIO data reads/writes to `INDT*` bank registers in the `0xFFC4000C` to `0xFFC4500C` range.

## Risks

- SH7734 has a three-layer mux model: GPSR enables function mode, IPSR chooses one function among alternatives, and MOD_SEL selects route families. Missing a MOD_SEL dependency in `PINMUX_IPSR_MSEL` can make the IPSR choice insufficient on real hardware.
- The enum and register tables are very large and positional. GPSR/IPSR field-width mistakes can shift many unrelated functions.
- Bank 5 has only 12 valid pins. The high reserved bits in `GPSR5`, `INOUTSEL5`, and `INDT5` require careful placeholder handling.
- Comments such as `/* Need check*/` near one GPSR4 selector indicate at least one mapping may have had uncertain provenance in the source table.
- The `.unlock_reg` is critical. If the integration path ignores it, writes to protected PFC registers may fail even when the table is otherwise correct.

## Test/Build Signals

- Compilation verifies that generated GP macros, enum tokens, and function marks are syntactically consistent with `sh_pfc.h`.
- PFC registration should confirm the core accepts `sh7734_pinmux_info`, including the unlock register and 32-bit register descriptors.
- Static table validation should focus on `PINMUX_IPSR_MSEL` entries, ensuring every function that needs a MOD_SEL selector has one and every selector token is present in `MOD_SEL1` or `MOD_SEL2`.
- Runtime testing should cover GPIO direction/data on banks 0 through 5, with special attention to bank 5 reserved bits.
- Hardware validation should exercise representative complex muxes: SD/MMC, LCD/DU, VI, Ethernet/RMII/ET0, serial routes, audio/SSI, and interrupt pins.
