# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7203.c

## Purpose

`pfc-sh7203.c` is the SH7203 pinmux description for the legacy SuperH-style Renesas `sh_pfc` driver. It exports static metadata that lets the common PFC core enumerate GPIO pins, expose alternate functions through the older `func_gpios` interface, and program SH7203 port control, I/O direction, interrupt-selection, and data registers.

The covered pins are ports PA, PB, PC, PD, PE, and PF. The function list includes external interrupts and PINT inputs, watchdog/debug/reference outputs, CAN, IIC channels, DMA handshakes, ADC trigger, external bus controller signals, timers, serial ports, audio/SSI, NAND flash controller, and LCD controller signals.

## Important APIs/Data Structures

- The anonymous enum defines ordered ranges for `PINMUX_DATA`, `PINMUX_INPUT`, `PINMUX_OUTPUT`, `PINMUX_FUNCTION`, and `PINMUX_MARK`. These symbols are compact IDs used by `PINMUX_DATA()`, register field descriptors, and the final SoC info descriptor.
- `FORCE_IN` and `FORCE_OUT` are synthetic direction symbols used for pins or functions that are fixed input/output rather than controlled by a normal I/O register bit.
- `pinmux_data[]` maps each GPIO data symbol or alternate function mark to the mode bits and direction symbols required to enable it. Examples include PB CAN/IIC/IRQ alternatives, PC/PD/PE external-bus and DMA alternatives, PF SSI/NAND/LCDC alternatives, and LCD data/control outputs.
- `pinmux_pins[]` lists the GPIO-capable pins exposed to the core through `PINMUX_GPIO()`. It covers PA7-PA0, PB12-PB0, PC14-PC0, PD15-PD0, PE15-PE0, and PF30-PF0.
- `PINMUX_FN_BASE` is derived from `ARRAY_SIZE(pinmux_pins)` and anchors the function GPIO numbering used by `GPIO_FN()`.
- `pinmux_func_gpios[]` is the legacy function export table. Instead of modern pin groups/functions, each alternate signal is presented as a function GPIO entry such as `GPIO_FN(TXD0)`, `GPIO_FN(LCD_DATA15)`, or `GPIO_FN(DACK0_PD)`.
- `pinmux_config_regs[]` describes SH7203 PFC configuration registers. It includes I/O direction registers such as `PBIORL`, `PCIORL`, `PDIORL`, `PEIORL`, and `PFIORH/L`, mode-control registers such as `PBCRL*`, `PCCRL*`, `PDCRL*`, `PECRL*`, and `PFCR*`, plus `IFCR` for PB12 interrupt/reference-output selection.
- `pinmux_data_regs[]` maps port data registers, such as `PADRL`, `PBDRL`, `PCDRL`, `PDDRL`, `PEDRL`, `PFDRH`, and `PFDRL`, to the corresponding data symbols.
- `sh7203_pinmux_info` is the exported `struct sh_pfc_soc_info` tying all legacy tables together.

## Control Flow

Runtime behavior is table-driven by the common `sh_pfc` core. The SH7203 platform code selects `sh7203_pinmux_info`, and the core reads the pin inventory, function GPIO table, config registers, data registers, and mux data.

When a consumer requests a GPIO direction, the core resolves the pin to a `*_IN` or `*_OUT` symbol and writes the matching I/O direction register bit from `pinmux_config_regs[]`. When a consumer requests an alternate function through a `GPIO_FN()` entry, the core resolves the mark through `pinmux_data[]`, then programs the required port mode bits and any direction or fixed-direction selector. GPIO read/write operations use `pinmux_data_regs[]` to find the correct port data register bit.

There are no local probe functions, callbacks, or branching runtime algorithms in this file. The only explicit C control structure is the static table construction and sentinel-terminated register arrays.

## Dependencies

The file includes `<linux/kernel.h>` for kernel helpers and `<cpu/sh7203.h>` for SH7203 CPU/platform definitions. It also includes `"sh_pfc.h"` for the shared PFC structures and macros, including `struct sh_pfc_soc_info`, `struct sh_pfc_pin`, `struct pinmux_func`, `PINMUX_GPIO`, `GPIO_FN`, `PINMUX_DATA`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, and `GROUP`.

The implementation depends on the legacy `sh_pfc` core's interpretation of input/output/function ID ranges and `func_gpios`, rather than the modern R-Car `groups`/`functions` model.

## Integration Points

The exported integration object is `sh7203_pinmux_info`. SH7203 board or platform code can use it to register the PFC with the common Renesas pinctrl/GPIO stack.

Function integration is through legacy function GPIO names from `pinmux_func_gpios[]`. Board code can request signals such as `CTX0`, `SDA3`, `DACK1_PE`, `D31`, `TIOC4A`, `TXD3`, `SSISCK0`, `FCE`, or `LCD_DATA0` as alternate pin functions.

The hardware integration points are the SH7203 port-control register addresses in the `0xfffe38xx` through `0xfffe3axx` range. Configuration registers select pin mode and direction, while data registers expose GPIO data bits for ports A through F.

## Risks

- The enum ordering is fragile. `PINMUX_INPUT_BEGIN/END`, `PINMUX_OUTPUT_BEGIN/END`, and `PINMUX_FUNCTION_BEGIN/END` ranges must match the IDs referenced in `pinmux_data[]` and `pinmux_config_regs[]`.
- Register field layouts use many reserved holes and variable-width groups. A width or ordering error in `PINMUX_CFG_REG_VAR()` can misprogram adjacent mode fields.
- Several entries rely on fixed direction through `FORCE_IN` or `FORCE_OUT`. Missing those constraints can expose an impossible GPIO direction or fail to configure an input-only interrupt/IIC signal correctly.
- Legacy `func_gpios` entries are flat function names, not grouped pinctrl states. There is less structural checking than in newer group/function tables, so a wrong `GPIO_FN()` or missing mark may compile but fail at request time.
- Copy/paste density is high. For example, closely named PB/PD/PE interrupt, DMA, and serial alternatives differ only by suffix, making wrong port-suffix mappings easy to miss.
- Function names are integration-facing for SH board code. Renaming or removing them can break platform data even though no device-tree binding is present in this file.

## Test/Build Signals

- Compile coverage should include the SH7203 PFC configuration so `sh7203_pinmux_info`, enum symbols, and register tables are checked against the shared `sh_pfc` headers.
- Static validation should confirm that every `GPIO_FN()` entry has a matching `*_MARK` in the enum and at least one `PINMUX_DATA()` mapping.
- Register-table review should compare `PBIORL`, `PBCRL*`, `IFCR`, `PC/P D/P E/PF` control registers, and data-register bit order against the SH7203 hardware manual.
- Runtime smoke tests should request representative GPIO input/output pins from each port and confirm data register access through `PADRL`, `PBDRL`, `PCDRL`, `PDDRL`, `PEDRL`, and `PFDRH/L`.
- Functional validation should exercise at least one signal per major peripheral family: CAN, IIC, DMA, external bus, timer, SCIF, SSI, NAND, and LCDC.
