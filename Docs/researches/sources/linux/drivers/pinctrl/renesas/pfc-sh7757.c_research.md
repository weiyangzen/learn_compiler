# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7757.c

## Purpose

`pfc-sh7757.c` is the SuperH SH7757 B0-step pin function controller description used by the shared Renesas `sh_pfc` pinctrl/GPIO framework. The file does not implement an independent platform driver. Instead, it defines the SH7757 pin inventory, GPIO data IDs, alternate-function marks, mux encodings, configuration registers, data registers, and the exported `sh7757_pinmux_info` descriptor consumed by common PFC code.

The covered hardware is broad for a SuperH part: ports `PTA` through `PTZ`, with some ports missing bit 7, and functions for local bus, Ethernet/RGMII, interrupts, ONFI NAND, PWM, timers, serial interfaces, SD/MMC/eMMC, LCD/video, USB, PCI, SIM, and related board-facing signals.

## Important APIs and Data Structures

- The anonymous `enum` partitions generated IDs into `PINMUX_DATA_*`, `PINMUX_INPUT_*`, `PINMUX_OUTPUT_*`, `PINMUX_FUNCTION_*`, and `PINMUX_MARK_*` ranges. These ranges are later exposed through `sh_pfc_soc_info.input`, `.output`, and `.function`.
- `pinmux_data[]` is the central mux translation table. It first maps each GPIO data ID to its input/output capabilities with `PINMUX_DATA(<port>_DATA, <port>_IN, <port>_OUT)`, then maps alternate-function marks to register selector IDs and port function IDs.
- `pinmux_pins[]` lists GPIO-capable pins with `PINMUX_GPIO()`, covering `PTA` to `PTZ` and preserving non-existent upper bits with omissions rather than dummy pins.
- `PINMUX_FN_BASE` separates physical GPIO pin numbers from function GPIO numbers.
- `pinmux_func_gpios[]` lists alternate functions exposed as GPIO-function names with `GPIO_FN()`. The comments group them by port and module, such as LBSC/RGMII on `PTA`, INTC/ONFI/TMU on `PTB`, SCIF/SSI/SD/eMMC/PCI/USB/LCDC across later ports.
- `pinmux_config_regs[]` describes the PFC control registers, mostly 16-bit `P?CR` registers at `0xffec0000` and following addresses. Entries use `PINMUX_CFG_REG()` with 2-bit fields for function, output, input, and reserved states.
- `pinmux_data_regs[]` describes 8-bit data registers `PADR` through `PZDR` at `0xffec0034` through `0xffec0066`, with zero placeholders for unavailable pins.
- `sh7757_pinmux_info` is the exported `const struct sh_pfc_soc_info` that ties all tables together under the name `sh7757_pfc`.

## Control Flow

This file is almost entirely declarative. At build time, the enum and table initializers produce a compact set of numeric IDs and lookup arrays for the common PFC core. There are no local probe functions, callbacks, or register-writing helpers.

At runtime, board or SoC registration code supplies `sh7757_pinmux_info` to the shared `sh_pfc` layer. The shared layer uses `.pins` and `.func_gpios` to enumerate GPIOs and function GPIOs, `.pinmux_data` to translate requested functions into selector values, `.cfg_regs` to program direction/function control fields, and `.data_regs` to read or write GPIO data bits.

The common driver is responsible for interpreting the sentinel-terminated register arrays and for enforcing the ID ranges in `.input`, `.output`, and `.function`.

## Dependencies

- `<linux/kernel.h>` provides common kernel macros such as `ARRAY_SIZE`.
- `<cpu/sh7757.h>` supplies SH7757-specific GPIO/function symbolic names used by `PINMUX_GPIO()` and `GPIO_FN()`.
- `"sh_pfc.h"` supplies `struct sh_pfc_soc_info`, `struct sh_pfc_pin`, `struct pinmux_func`, `struct pinmux_cfg_reg`, `struct pinmux_data_reg`, and the `PINMUX_*`/`GPIO_FN` macro framework.
- The file depends on the shared Renesas/SuperH PFC core to consume the exported table; no Linux pinctrl, gpiolib, or platform APIs are called directly here.

## Integration Points

The integration boundary is `sh7757_pinmux_info`. Other SH7757 platform code links against this exported object and passes it into the common PFC driver. Function names in `pinmux_func_gpios[]` are the names visible to legacy function-GPIO users through the SuperH PFC API.

Hardware integration is encoded by register address tables. The control register block starts at `PACR` (`0xffec0000`) and continues through port control registers; data registers start at `PADR` (`0xffec0034`) and continue through `PZDR`. The zero slots in data-register groups are significant because they keep hardware bit positions aligned for ports with fewer than eight pins.

The file also integrates peripheral aliases with shared marks. For example, eMMC and ONFI share `PTZ` pins through separate mark entries, and LBSC data pins use `PTY`/related marks.

## Risks

- The enum order, `pinmux_data[]`, and register field tables must remain consistent. A single missing ID can shift later selector values without producing an obvious local logic error.
- Register groups rely on exact bit ordering. Reserved zeros in `pinmux_config_regs[]` and `pinmux_data_regs[]` preserve hardware positions; replacing them with real IDs or moving them can corrupt neighboring pins.
- This file covers many ports and alternate functions, so copy/paste mistakes in mark-to-selector mappings can compile cleanly while programming the wrong peripheral function.
- Because there is no local runtime validation, most issues surface only when a board requests a specific pin or when hardware is exercised.
- Comments contain module groupings but the compiler does not enforce that a `GPIO_FN()` entry matches the intended port or module.

## Test and Build Signals

- Build coverage should compile the SuperH/Renesas PFC configuration that includes SH7757 support and verify that `sh7757_pinmux_info` resolves.
- Compiler failures usually indicate missing symbols from `<cpu/sh7757.h>`, malformed `PINMUX_*` macro usage, bad array initializers, or incorrect sentinel placement.
- Runtime probe should expose the `sh7757_pfc` table through the shared PFC core and enumerate expected GPIO pins and function GPIOs.
- Hardware smoke tests should cover representative GPIO input/output on several ports, plus alternate functions from high-risk shared groups such as ONFI/eMMC on `PTZ`, Ethernet/RGMII, SCIF/SSI, SD/MMC, LCD, USB, and PCI.
- Register-level validation should confirm that control registers select input, output, and function states as encoded by the 2-bit `P?CR` fields and that data registers read/write the intended bit positions.
