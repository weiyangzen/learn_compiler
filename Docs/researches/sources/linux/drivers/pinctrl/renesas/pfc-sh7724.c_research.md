# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7724.c

## Purpose

`pfc-sh7724.c` is the SH7724 SoC pinmux description used by the common Renesas SuperH PFC driver. It is based on the SH7723-style table layout but expands the function set and pin coverage for SH7724.

The file defines GPIO ports `PTA` through `PTZ` and alternate functions for BSC, KEYSC, ATAPI, TPU, LCDC, SCIF0-5, FSI, AUD, VIO/VIO0/VIO1, Ethernet RMII, system status, VOU, MSIOF0/1, DMAC, SDHI0/1, MMC, IrDA, TSIF, and IRQ inputs.

## Important APIs/Data Structures

- The anonymous `enum` contains data, input, output, function, and mark ranges. Function tokens include per-port `PT*_FN` values and many one-bit selector tokens such as `PSA15_0`, `PSA15_1`, `PSB*`, `PSC*`, `PSD*`, and `PSE*`.
- `static const u16 pinmux_data[]` binds GPIO data tokens and function marks to required mux choices. It begins with normal GPIO data entries and later associates function marks such as bus, LCD, serial, video, audio, storage, and IRQ functions with port-function and selector requirements.
- `static const struct sh_pfc_pin pinmux_pins[]` lists concrete GPIO pins. SH7724 is mostly 8-bit ports but has SoC-specific holes, for example no `PTJ4` and no `PTS7`.
- `static const struct pinmux_func pinmux_func_gpios[]` exports named functions through `GPIO_FN(...)`; its categories mirror the major on-chip peripherals and expose multiple route alternatives where supported.
- `static const struct pinmux_cfg_reg pinmux_config_regs[]` defines 16-bit port control registers `PACR` through `PZCR` plus one-bit selector registers `PSELA` through `PSELE`.
- `static const struct pinmux_data_reg pinmux_data_regs[]` maps 8-bit data registers `PADR` through `PZDR`.
- `const struct sh_pfc_soc_info sh7724_pinmux_info` is the single exported SoC descriptor.

## Control Flow

No functions execute in this file. The control behavior is encoded in data tables. The common PFC core receives `sh7724_pinmux_info`, classifies requested tokens using the exported enum ranges, resolves the requested GPIO or function through `pinmux_data`, and writes the relevant register fields described by `pinmux_config_regs` and `pinmux_data_regs`.

For GPIO operation, a port data token maps to an input and/or output selector, and the data register table identifies the bit used for value reads or writes. For alternate functions, a mark usually maps to a `PT*_FN` token and, for multiplexed routes, to an additional `PSEL*` token that chooses between two SoC-level signal sources.

## Dependencies

- Includes `<linux/kernel.h>` for kernel helper macros and types.
- Includes `<cpu/sh7724.h>` for SH7724 platform definitions.
- Includes `"sh_pfc.h"` for the pinmux table macros and structure declarations.
- Requires the common `sh_pfc` implementation to register the PFC, expose GPIO/function names, and program hardware registers from these static descriptors.

## Integration Points

- `sh7724_pinmux_info.name` is `"sh7724_pfc"`.
- `.input`, `.output`, and `.function` map the local enum boundaries into the common core.
- `.pins` and `.func_gpios` publish the GPIO and alternate function inventories.
- `.cfg_regs` points at the SH7724 control/selector register map rooted at `0xa4050100`.
- `.data_regs` points at 8-bit GPIO data registers in the `0xa4050120` and `0xa4050160` ranges.
- The function table integrates directly with board pin requests through `GPIO_FN(...)` names such as `SCIF*`, `SDHI*`, `RMII_*`, `MSIOF*`, and `VIO*`.

## Risks

- SH7724 adds many route alternatives compared with earlier variants. Function marks with similar names, such as `SCIF3_V_*` versus `SCIF3_I_*` or `VIO0_*` versus `VIO1_*`, are easy to bind to the wrong selector bit.
- Selector registers are one-bit fields with reserved holes. A missing zero placeholder in `PSELA` through `PSELE` can shift every later selector.
- Data register layouts must preserve absent pins, especially sparse spots such as `PTG7/PTG6`, `PTJ4`, and `PTS7`.
- Some peripheral groups share physical pins across bus, LCD, video, audio, serial, and storage functions. Table errors can cause build-clean but hardware-visible conflicts.

## Test/Build Signals

- Compilation with the SuperH PFC framework is the first signal that all enum tokens, marks, and structure initializers are well formed.
- PFC core table checks should confirm that all exported `GPIO_FN(...)` names have matching `PINMUX_DATA(...)` entries and that all data register entries point at data-range tokens.
- Runtime smoke tests should request representative GPIOs from full and sparse ports, then request selector-heavy functions from SCIF, LCDC, VIO, RMII, SDHI/MMC, and ATAPI.
- Hardware validation should include direction tests on GPIOs and peripheral loopback or probe tests for serial, storage, display/video, and Ethernet pins because most defects here are mux-routing defects rather than C control-flow defects.
