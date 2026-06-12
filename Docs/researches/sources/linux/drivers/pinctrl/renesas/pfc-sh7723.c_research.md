# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7723.c

## Purpose

`pfc-sh7723.c` describes the SH7723 pin function controller for the shared Renesas SuperH PFC framework. It provides static data for GPIO pins, alternate function marks, selector options, port control registers, and port data registers.

The file is table-driven. It covers GPIO ports `PTA` through `PTZ` and exposes peripheral functions for SCIF0-5, CEU/VIO, LCDC, IRQ, audio, SDHI0/1, SIUA/SIUB, IrDA, VOU, KEYSC, MSIOF0/1, TSIF, FLCTL, DMAC, ADC, CPG, TPU, BSC, and ATAPI.

## Important APIs/Data Structures

- The anonymous `enum` defines token ranges for data, input, output, function, and mark values. Unlike SH7722, this file places `PINMUX_FUNCTION_BEGIN` before `PINMUX_MARK_BEGIN`, but the exported ranges still identify the same conceptual groups.
- `static const u16 pinmux_data[]` maps GPIO data and alternate function marks to their required mux tokens. GPIO entries use `PINMUX_DATA(PTx_DATA, PTx_IN, PTx_OUT)`; function entries combine marks with port-function tokens and selector bits such as `PSA*`, `PSB*`, `PSC*`, and `PSD*`.
- `static const struct sh_pfc_pin pinmux_pins[]` lists the physical GPIOs. Most ports are full 8-bit ports, but the file preserves SoC-specific holes such as `PTE7/PTE6`, `PTJ6/PTJ4`, and upper `PTQ` pins.
- `static const struct pinmux_func pinmux_func_gpios[]` is the named function export table. It includes alternate instances by port, such as SCIF functions on `PTT`, `PTU`, `PTS`, `PTV`, `PTE`, and `PTN`, and SDHI0 variants on `PTD` and `PTS`.
- `static const struct pinmux_cfg_reg pinmux_config_regs[]` defines 16-bit configuration registers `PACR` through `PZCR` plus selector registers `PSELA` through `PSELD`.
- `static const struct pinmux_data_reg pinmux_data_regs[]` defines 8-bit data registers `PADR` through `PZDR`, with zero placeholders for unavailable bits.
- `const struct sh_pfc_soc_info sh7723_pinmux_info` exports the aggregate SoC table.

## Control Flow

The file contributes static descriptors only. The shared PFC core uses `sh7723_pinmux_info` to translate a requested GPIO or function into table tokens, then writes the corresponding fields in the configured MMIO registers. GPIO direction is selected through `PT*_IN` and `PT*_OUT` entries in the port control registers; alternate functions select the `PT*_FN` mode and, where necessary, an additional `PSEL*` selector value.

The main functional path for alternate functions is: a client requests a `GPIO_FN(...)` identifier, the core locates the mark in `pinmux_data`, resolves required function and selector tokens, then applies those tokens via `pinmux_config_regs`.

## Dependencies

- Includes `<linux/kernel.h>` for kernel helpers such as `ARRAY_SIZE`.
- Includes `<cpu/sh7723.h>` for SH7723-specific platform context.
- Includes `"sh_pfc.h"` for all PFC macros, enum-token conventions, and structure definitions.
- Depends on the shared SuperH PFC implementation to interpret `struct sh_pfc_soc_info`, perform lookups, and program MMIO registers.

## Integration Points

- `sh7723_pinmux_info.name` is `"sh7723_pfc"`.
- `.input`, `.output`, and `.function` publish the enum ranges used by the core to distinguish direction and function tokens.
- `.pins` exposes GPIO pins; `.func_gpios` exposes the alternate function namespace used by board/platform code.
- `.cfg_regs` maps pin mode and selector programming to the `0xa4050100` register area.
- `.data_regs` maps GPIO data access to `0xa4050120` through `0xa405016c`.
- `PINMUX_FN_BASE` connects the function GPIO numbering layout to the number of concrete pins.

## Risks

- The file relies on positional correspondence between enum tokens, `pinmux_data`, and register `GROUP(...)` fields. Off-by-one errors are especially likely in variable-width selector registers.
- Many functions have multiple route variants, for example SCIF and SDHI functions available on different ports. A wrong `PS*` selector dependency can expose a valid function name but route it to the wrong pins.
- Sparse register bits are represented with reserved-width groups and zero placeholders. Any mismatch between `PINMUX_CFG_REG` and `PINMUX_CFG_REG_VAR` layouts can shift subsequent fields.
- Some GPIOs are output-only or input-only, notably in ports such as `PTG`, `PTJ`, and `PTQ`; treating them as bidirectional would create invalid board configurations.

## Test/Build Signals

- A successful SuperH kernel build catches missing symbols, malformed initializer types, and enum/register-token spelling mistakes.
- Static PFC consistency checks should verify that each `GPIO_FN(...)` has a reachable `PINMUX_DATA(...)` mark and that selector tokens are included for alternate routes.
- Runtime validation should include GPIO direction tests on both full and sparse ports, plus function tests for duplicated route families such as SCIF0-5 and SDHI0.
- Board boot logs from PFC registration are useful smoke signals, but hardware tests are required for selector-dependent blocks such as LCDC, CEU, ATAPI, and MSIOF.
