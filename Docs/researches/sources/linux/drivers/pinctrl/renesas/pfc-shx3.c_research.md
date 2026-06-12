# Research: sources/linux/drivers/pinctrl/renesas/pfc-shx3.c

## Purpose

`pfc-shx3.c` is the static PFC description for the SH-X3 prototype CPU. It supplies the shared Renesas/SuperH `sh_pfc` core with GPIO pins, input/output/function IDs, alternate-function marks, mux translation entries, configuration registers, data registers, and the exported `shx3_pinmux_info` descriptor.

The pin inventory covers ports `PA` through `PH`, with `PH` exposing only `PH5..PH0`. Function coverage is smaller than the SH7757/SH778x files and focuses on external data/bus pins, chip-select/write-control signals, status output, and IRQ output.

## Important APIs and Data Structures

- The anonymous `enum` declares all data, input, output, function, and mark IDs. `PINMUX_*_BEGIN` and `PINMUX_*_END` sentinels are exported through `shx3_pinmux_info`.
- `pinmux_data[]` maps GPIO data IDs to input/output capabilities and maps alternate-function marks such as `D31..D16`, `BACK`, `BREQ`, `WE3`, `WE2`, `CS6`, `CS5`, `CS4`, `STATUS0`, and `IRQOUT` to port function IDs.
- `pinmux_pins[]` declares physical GPIO-capable pins with `PINMUX_GPIO()` for ports `PA` through `PH`, respecting the limited `PH` range.
- `PINMUX_FN_BASE` separates physical GPIO numbering from function GPIO numbering.
- `pinmux_func_gpios[]` exposes the SH-X3 alternate functions as legacy function GPIOs.
- `pinmux_config_regs[]` defines 32-bit control registers such as `PABCR`, `PCDCR`, `PEFCR`, and `PGHCR` beginning at `0xffc70000`. Each entry uses 2-bit fields in function/output/input/reserved order.
- `pinmux_data_regs[]` defines 32-bit data registers `PABDR`, `PCDDR`, `PEFDR`, and `PGHDR` beginning at `0xffc70010`, using zero slots to preserve unused upper/lower byte positions within combined port registers.
- `shx3_pinmux_info` is the exported SoC info object named `shx3_pfc`.

## Control Flow

This file contains no executable callbacks or driver probe path. At build time, the enum and static arrays generate the full description needed by the common PFC layer. At runtime, the common layer consumes `shx3_pinmux_info`, resolves requested GPIO/function operations through `pinmux_data[]`, and applies register updates based on `pinmux_config_regs[]` and `pinmux_data_regs[]`.

The combined 32-bit register layout is the main behavioral distinction from the smaller 8-bit data-register files. The common PFC code must treat each `PINMUX_CFG_REG()` or `PINMUX_DATA_REG()` entry according to the width encoded in the table.

## Dependencies

- `<linux/kernel.h>` for `ARRAY_SIZE` and common definitions.
- `<cpu/shx3.h>` for SH-X3 pin and function tokens.
- `"sh_pfc.h"` for PFC data structures and macro helpers.
- Shared `sh_pfc` runtime code for registration, GPIO access, and mux programming.

## Integration Points

`shx3_pinmux_info` is the external integration point. Platform code selects this descriptor for SH-X3 and hands it to the common PFC implementation.

Function selection integrates through the names in `pinmux_func_gpios[]`, while register programming integrates through the fixed `0xffc70000` control-register base range and `0xffc70010` data-register range. The file uses combined port-pair registers (`PAB*`, `PCD*`, `PEF*`, `PGH*`), so bit ordering across paired ports is an important integration contract.

## Risks

- The 32-bit combined register tables have many zero padding entries. Incorrect padding can shift an entire port's GPIO data or control bits.
- The file describes prototype CPU hardware, so there may be less incidental runtime coverage than for production SoCs.
- Function names are sparse and legacy-style; board code may rely on exact `GPIO_FN()` names rather than higher-level pinctrl groups.
- As with other SuperH PFC tables, compile success does not prove that a function mark selects the intended hardware signal.
- The `PH` partial-port handling must stay aligned across `pinmux_pins[]`, `pinmux_data[]`, config registers, and data registers.

## Test and Build Signals

- Build with SH-X3 PFC support enabled and ensure `shx3_pinmux_info` links successfully.
- Compiler errors catch missing `shx3.h` symbols, malformed macro initializers, and incorrect table sentinels.
- Runtime smoke tests should confirm registration of `shx3_pfc`, GPIO enumeration for ports `PA` through `PH`, and availability of function GPIOs such as data bus, chip select, status, and IRQ output.
- Register tests should cover paired-port 32-bit control/data registers and validate that `PA/PB`, `PC/PD`, `PE/PF`, and `PG/PH` bit positions are correct.
- Hardware validation should include GPIO input/output plus representative bus/control alternate functions.
