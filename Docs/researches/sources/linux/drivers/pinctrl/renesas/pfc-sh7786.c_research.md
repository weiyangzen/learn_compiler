# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7786.c

## Purpose

`pfc-sh7786.c` describes the SuperH SH7786 pin function controller for the shared Renesas `sh_pfc` framework. It is based on the SH7785 pinmux style but encodes the smaller/different SH7786 port and alternate-function matrix. The file exports one SoC descriptor, `sh7786_pinmux_info`, that lets the common PFC core enumerate pins, select alternate functions, configure GPIO direction, and access port data registers.

The hardware model includes ports `PA` through `PJ`, with partial ports such as `PE7..PE6`, `PG7..PG5`, and `PJ7..PJ1`. Function marks include display and RGB data, Ethernet-style signals, HSPI, SSI, SDIF, timer clock, interrupt-level pins, and related control signals.

## Important APIs and Data Structures

- The anonymous `enum` provides the numeric ID space for data, input, output, function, and mark values. The exported `.input`, `.output`, and `.function` ranges in `sh7786_pinmux_info` depend on these sentinel boundaries.
- `pinmux_data[]` maps each GPIO data token to input/output selector tokens and maps function marks to the selector values needed in SH7786 PFC registers. Several marks require multiple selector values such as `P2MSEL*` plus a port function token.
- `pinmux_pins[]` lists all GPIO-capable pins through `PINMUX_GPIO()`.
- `PINMUX_FN_BASE` separates physical GPIO pins from function GPIO IDs.
- `pinmux_func_gpios[]` exposes alternate function names, including paired display/Ethernet aliases such as `DR*`/`ETH_TXD*`, `DG*`/Ethernet receive/control aliases, HSPI pins, SDIF pins, `SSI3_SCK`, and `FSE`.
- `pinmux_config_regs[]` defines 16-bit port control registers at `0xffcc0000` and following addresses. Most pins use 2-bit function/output/input/reserved fields; some registers also encode `P2MSEL` selector bits.
- `pinmux_data_regs[]` defines 8-bit data registers `PADR` through `PJDR` at `0xffcc0020` and following addresses, with reserved zero slots for absent pins.
- `sh7786_pinmux_info` binds the pins, function GPIOs, config registers, data registers, and mux table into a single `struct sh_pfc_soc_info`.

## Control Flow

This source has no local runtime functions. Its control flow is the shared PFC core's table-driven path: platform code supplies `sh7786_pinmux_info`, the core resolves GPIO/function requests against `pinmux_pins[]`, `pinmux_func_gpios[]`, and `pinmux_data[]`, then writes the register fields described by `pinmux_config_regs[]` or accesses GPIO values through `pinmux_data_regs[]`.

Selector combinations are resolved by data entries rather than local code. For example, a function mark can require both a module-select token and a port function token, and the common layer applies the required selector chain.

## Dependencies

- `<linux/kernel.h>` for kernel utility macros.
- `<cpu/sh7786.h>` for SH7786 pin/function symbolic constants.
- `"sh_pfc.h"` for the SuperH PFC data structures and macro definitions.
- The common `sh_pfc` driver provides all runtime behavior; this file only supplies its static SoC data.

## Integration Points

`sh7786_pinmux_info` is the file's external integration point. It is linked by the SH7786 platform PFC registration path and identified as `sh7786_pfc`.

Register-level integration is hard-coded through the `0xffcc0000` control-register range and the `0xffcc0020` data-register range. Partial port layout matters: the `PE`, `PG`, and `PJ` data register entries include zero placeholders so that bit positions match hardware.

Function-name integration comes from `pinmux_func_gpios[]`. Existing users depend on these legacy SuperH function GPIO names when selecting SH7786 alternate functions.

## Risks

- Selector dependencies using `P2MSEL*` tokens are fragile because the order and grouping must match hardware register fields.
- Partial ports and zero placeholders can hide off-by-one errors; a wrong placeholder can make an otherwise valid GPIO access touch the wrong bit.
- The file inherits structure from SH7785 but the SH7786 pin inventory differs, so mechanical changes copied between the files can introduce invalid SH7786 signals.
- There is no local range checking for function marks; malformed table entries compile if the referenced enum tokens exist.
- Hardware-only validation is needed for many functions because static compilation cannot prove that a selector value routes the expected signal.

## Test and Build Signals

- Build with SH7786 PFC support enabled and verify that `sh7786_pinmux_info` links.
- Compiler diagnostics catch missing `<cpu/sh7786.h>` symbols, malformed macro expansions, and sentinel or initializer errors.
- Runtime registration should show the `sh7786_pfc` SoC info in the shared PFC path and expose expected GPIO/function entries.
- GPIO testing should cover each full and partial port, especially `PE`, `PG`, and `PJ`.
- Peripheral validation should exercise display/RGB, Ethernet alternate aliases, HSPI, SDIF, SSI, timer clock, and interrupt-level functions to catch selector-table mistakes.
