# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7264.c

## Purpose

`pfc-sh7264.c` describes the SH7264 pin function controller for the legacy Renesas `sh_pfc` driver. It supplies static SoC data for GPIO enumeration, legacy function-GPIO exports, pin function selection, I/O direction control, and data-register access.

The file covers ports A, B, C, D, E, F, G, H, J, and K, with Port I absent on the device. Port H is special: the source notes that it has no data register and its data is connected through the Port H port register. Exposed functions include external interrupts/PINT, SD, CAN, PWM, IrDA, watchdog, DMAC, ADC trigger, external bus controller, timers, SCIF, RSPI, IIC, SSI/SIOF/SPDIF audio, NAND flash controller, and VDC3/LCD/DV video signals.

## Important APIs/Data Structures

- The anonymous enum defines all pinmux IDs in legacy ranges: data IDs, input IDs, output IDs, function selector IDs, and public function marks.
- The `*_IOR_IN`/`*_IOR_OUT` symbols represent per-port I/O direction choices for ports that use explicit I/O direction registers. `FORCE_IN` and `FORCE_OUT` handle fixed-direction cases.
- `pinmux_data[]` maps each data or function mark to the mode bits and direction requirements needed by the hardware. It contains per-port mappings from PB external-bus address pins through PG/PJ/PK video, SD, serial, CAN, PWM, and audio alternatives.
- `pinmux_pins[]` lists GPIO pins for ports A, B, C, D, E, F, G, J, and K through `PINMUX_GPIO()`. Port H data IDs exist for analog input function selection, but Port H is not listed in `pinmux_pins[]` because it lacks a normal data register path.
- `PINMUX_FN_BASE` anchors legacy function GPIO numbering after the physical GPIO pins.
- `pinmux_func_gpios[]` exports alternate functions through `GPIO_FN()`, grouped by comments for INTC, WDT, SD, CAN, PWM, IEBus/IrDA, DMAC, ADC, BSC, TMU, SCIF, RSPI, IIC, SSI, SIOF, SPDIF, NAND, and VDC3/LCD.
- `pinmux_config_regs[]` maps hardware configuration registers to mux and direction symbols. It includes `PAIOR0`, PB/PC/PD/PE/PF/PG/PJ/PK control and I/O registers, plus `PHCR0/1` for Port H function selection.
- `pinmux_data_regs[]` maps data register bits to data IDs for ports A, B, C, D, E, F, G, J, and K. It intentionally lacks a normal Port H data register entry.
- `sh7264_pinmux_info` is the exported `struct sh_pfc_soc_info` consumed by the legacy `sh_pfc` core.

## Control Flow

The file does not implement a probe routine or request-time logic. At runtime, platform registration passes `sh7264_pinmux_info` to the common PFC core. The core uses `.input`, `.output`, and `.function` ranges to classify enum IDs, `.pins` to expose GPIO pins, `.func_gpios` to expose alternate functions, `.cfg_regs` to write mux and direction selectors, `.data_regs` to access GPIO data, and `.pinmux_data` to resolve marks to hardware selector values.

GPIO direction requests resolve to `*_IN` or `*_OUT` symbols and then to the corresponding `*IOR*` register fields. Function requests resolve a `GPIO_FN()` entry to a `*_MARK`, find its required mode symbols in `pinmux_data[]`, and program the relevant `*CR*` register fields. Data read/write operations use the port data register table.

## Dependencies

The file includes `<linux/kernel.h>` for kernel helpers, `<cpu/sh7264.h>` for SH7264 CPU/platform definitions, and `"sh_pfc.h"` for all Renesas PFC macros and structures.

Key local infrastructure from `sh_pfc.h` includes `struct sh_pfc_soc_info`, `struct sh_pfc_pin`, `struct pinmux_func`, `PINMUX_GPIO`, `GPIO_FN`, `PINMUX_DATA`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, and `GROUP`. The source relies on the legacy `func_gpios` path rather than the newer `struct sh_pfc_pin_group` and `struct sh_pfc_function` model.

## Integration Points

The integration object is `sh7264_pinmux_info`. The surrounding SuperH/Renesas platform code uses it to register SH7264-specific pin control with the shared PFC core.

Board or platform code integrates through the legacy function GPIO names in `pinmux_func_gpios[]`. Representative names include `SD_CLK`, `CRX0`, `PWM1A`, `TEND0`, `ADTRG`, `A25`, `D15`, `TIOC0A`, `TXD7`, `RSPCK0`, `SCL2`, `SSISCK0`, `SIOFTXD`, `SPDIF_OUT`, `FCE`, `DV_CLK`, and `LCD_DATA15`.

The hardware integration points are register addresses in the `0xfffe38xx` and `0xfffe39xx` ranges. Mode-control registers select alternate functions, I/O registers select GPIO direction, and data registers expose per-port GPIO levels. Port H function selection is represented through `PHCR0/1`, but ordinary data-register access is not available for that port in `pinmux_data_regs[]`.

## Risks

- Port H is special and easy to mishandle: it has data symbols and function marks for `PHAN*`, but no normal data register in `pinmux_data_regs[]` and no `PINMUX_GPIO(PH*)` entries in `pinmux_pins[]`.
- The enum ranges and `PINMUX_FN_BASE` must remain synchronized with `pinmux_pins[]` and `pinmux_func_gpios[]`; otherwise function GPIO numbering can drift.
- Many mode fields have sparse legal values. The zeros in `pinmux_config_regs[]` are meaningful invalid/reserved encodings, and moving them can make invalid hardware states selectable.
- Several signals appear on alternate ports, such as SD on PG or PK, CAN routes, serial routes, and shared SSI/SIOF/SPDIF audio signals. Wrong suffixes in `PINMUX_DATA()` entries can select the wrong pad.
- Some data mappings look highly repetitive and are vulnerable to copy/paste errors, especially PG/PJ/PK PWM, SD, LCD, and serial alternatives.
- Legacy function names are consumed externally by board/platform code. Changing them can break integrations without producing local compile errors.

## Test/Build Signals

- Compile coverage should include the SH7264 PFC configuration so all enum IDs, `GPIO_FN()` entries, register descriptors, and the exported `sh7264_pinmux_info` are type-checked.
- Static checks should ensure each function mark listed in `pinmux_func_gpios[]` has a corresponding `PINMUX_DATA()` entry and that all data IDs in `pinmux_data_regs[]` exist in the enum.
- Register review should verify each `PA/PB/PC/PD/PE/PF/PG/PH/PJ/PK` control register field against the SH7264 hardware manual, paying particular attention to sparse mode encodings and reserved holes.
- Runtime GPIO tests should cover representative pins from each normal data-register-backed port: A, B, C, D, E, F, G, J, and K.
- Functional validation should exercise alternate routes for SD, CAN, PWM, DMAC, BSC, TMU, SCIF, RSPI, IIC, audio, NAND, and LCD/VDC3, plus a check that Port H analog-function handling does not appear as ordinary GPIO data access.
