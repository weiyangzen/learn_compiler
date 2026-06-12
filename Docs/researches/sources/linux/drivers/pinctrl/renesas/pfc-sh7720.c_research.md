# Research: sources/linux/drivers/pinctrl/renesas/pfc-sh7720.c

## Purpose

`pfc-sh7720.c` describes the Renesas SH7720 pin function controller for the shared SuperH/Renesas `sh_pfc` pinctrl subsystem. It is a compact static SoC description that enumerates GPIO data and direction IDs, maps alternate function marks to selector bits, lists GPIO-capable pins, exposes legacy function-GPIO names, and describes the SH7720 port control and data registers.

The file's exported `sh7720_pinmux_info` object lets the common PFC core configure SH7720 GPIO direction, GPIO data access, and peripheral pin muxing. There is no local device probe or dynamic discovery.

## Important APIs and Data Structures

- The main anonymous `enum` defines `PINMUX_DATA_*`, `PINMUX_INPUT_*`, `PINMUX_OUTPUT_*`, `PINMUX_FUNCTION_*`, and public mark ranges. GPIO ports are named PTA, PTB, PTC, PTD, PTE, PTF, PTG, PTH, PTJ, PTK, PTL, PTM, PTP, PTR, PTS, PTT, PTU, and PTV.
- Function selector enum values include per-pin `PTx_FN` entries and packed selector bits such as `PSELA_*`, `PSELB_*`, `PSELC_*`, and `PSELD_*` used for multiplexed peripheral choices.
- `pinmux_data[]` maps each GPIO data symbol or peripheral mark to the selector values that make it valid. It covers BSC, LCD, analog front-end, IIC, D/A and A/D triggers, USB, IRQ/IRL, PCC, audio/JTAG, DMA, SIOF0/1, SCIF0/1, TPU, SIM, MMC, and status signals.
- `pinmux_pins[]` exposes the GPIO-capable pins with `PINMUX_GPIO()`. The port widths are uneven: PTA-PTD have 8 pins, several ports have 7 or 5 pins, PTK has 4 pins, and PTV has 5 pins.
- `PINMUX_FN_BASE` separates regular GPIO pin descriptors from legacy function-GPIO descriptors.
- `pinmux_func_gpios[]` publishes alternate functions with `GPIO_FN()`. It groups functions by subsystem, including BSC, LCD, AFE, IIC, DAC/ADC, USB, INTC, PCC, audio/JTAG, DMAC, SIOF, SCIF, TPU, SIM, MMC, and SYSC.
- `pinmux_config_regs[]` maps control registers `PACR` through `PVCR` in the `0xa4050100` range. Most ports use 16-bit registers with 2-bit fields in the order function, output, reserved, input; variable descriptors handle ports with reserved high bits or shorter widths.
- `pinmux_data_regs[]` maps data registers `PADR` through `PVDR` in the `0xa4050140` range, plus `PDDR` at `0xa4050126`. Each `PINMUX_DATA_REG()` entry maps register bits to `PTx_DATA` symbols and uses zero for unavailable bits.
- `sh7720_pinmux_info` is the exported `struct sh_pfc_soc_info`, naming the SoC `"sh7720_pfc"` and supplying range metadata, pin descriptors, function GPIO descriptors, config/data register tables, and `pinmux_data[]`.

## Control Flow

Runtime behavior is handled by the shared PFC core:

1. Platform glue selects `sh7720_pinmux_info` for SH7720.
2. The common driver registers GPIO pins from `pinmux_pins[]` and function-GPIO names from `pinmux_func_gpios[]`.
3. Direction requests use the `input` and `output` enum ranges to find the correct `PACR`-style field in `pinmux_config_regs[]`.
4. GPIO reads and writes resolve a pin's `*_DATA` ID to a bit in `pinmux_data_regs[]`.
5. Peripheral mux requests resolve a `GPIO_FN()` name to a mark, validate the mark through `pinmux_data[]`, and program the corresponding port function bit plus any `PSEL*` selector bits.
6. The common PFC code performs the actual MMIO access; this file supplies only static tables.

There are no local IRQ mapping arrays, pin groups, pinctrl function arrays, pinconf bias callbacks, regulator callbacks, or SoC-specific init routines.

## Dependencies

- Includes `<linux/kernel.h>` for kernel types and macros.
- Includes `<cpu/sh7720.h>` for SH7720 CPU/platform pin definitions used by SuperH builds.
- Includes local `"sh_pfc.h"` for PFC macros and structures such as `PINMUX_DATA`, `PINMUX_GPIO`, `GPIO_FN`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, `PINMUX_DATA_REG`, `GROUP`, and `struct sh_pfc_soc_info`.
- Depends on the shared `sh_pfc` implementation to interpret the tables, expose GPIO/function state, and program hardware registers.

## Integration Points

- `sh7720_pinmux_info` is the file's sole exported integration object. The common PFC driver consumes it to register the `sh7720_pfc` controller.
- Legacy board code or platform data consumes the `GPIO_FN()` names in `pinmux_func_gpios[]`; those names are the functional ABI for selecting SH7720 alternate functions.
- Control-register descriptors map directly to SH7720 register addresses from `0xa4050100` through `0xa4050122`, and data-register descriptors map to `0xa4050140` through `0xa4050162` plus `PDDR`.
- PSEL selector values in `pinmux_data[]` integrate peripheral choices that share a port function bit, for example SCIF/SIM, TPU/MMC/LCD power-control alternatives, and bus/LCD/PCC overlaps.
- GPIO data integration must respect unavailable bits in narrow ports such as PTE, PTF, PTG, PTH, PTJ, PTK, PTL, PTP, PTS, PTT, PTU, and PTV.

## Risks

- The enum, `pinmux_data[]`, `pinmux_func_gpios[]`, and register descriptors must stay synchronized. A mismatch can expose a function name that cannot be programmed correctly.
- Many control registers use the repeated 2-bit pattern `FN, OUT, 0, IN`. Reversing this ordering or mishandling a reserved slot would invert direction or function selection for a port.
- Variable-width descriptors for shorter ports (`PKCR`, `PLCR`, `PPCR`, `PSCR`, `PTCR`, `PUCR`, `PVCR`) are sensitive to reserved high-bit counts.
- Uneven port widths and zero holes in `pinmux_data_regs[]` make bit-order mistakes easy, especially around 5-pin and 7-pin ports.
- Shared pads across LCD, MMC, TPU, SIM, SCIF, PCC, and bus-controller functions rely on correct `PSELA`/`PSELB`/`PSELC`/`PSELD` combinations. Wrong selector constraints may route a valid mark to the wrong peripheral.
- Function-GPIO names are external to the file; renames or removals can break board setup even if compilation still succeeds.

## Test and Build Signals

- A kernel build including SH7720 PFC support should catch undefined marks, malformed `PINMUX_DATA()` rows, bad register descriptor macros, and missing symbols in `sh7720_pinmux_info`.
- Runtime registration should expose a PFC named `sh7720_pfc`, GPIO pins for the declared PTA-PTV ports, and the expected legacy `GPIO_FN()` alternate functions.
- GPIO smoke tests should cover full 8-bit ports and shorter ports with zero holes, especially PTK/PTL/PTP/PTS/PTT/PTU/PTV.
- Mux tests should exercise representative BSC, LCD, USB, SCIF0/1, SIOF0/1, TPU, SIM, MMC, PCC, and IRQ/IRL functions.
- Hardware validation should check PSEL-controlled alternatives because they can appear valid to the table parser while selecting the wrong peripheral route if a selector bit is incorrect.
