# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx7d-pinfunc.h

## Purpose
This header is a pin-function binding table for the NXP i.MX7D device-tree layer. It provides preprocessor macros that encode the mux and pad-control metadata needed by DTS pinctrl entries to select one alternate function for each physical pad. The file is declarative rather than executable: its job is to give board DTS files a stable symbolic vocabulary for pin multiplexing without hard-coding register offsets inline.

## Important APIs/data structures
The core data structure is the macro namespace `MX7D_PAD_*__*`. Each macro expands to a 5-cell tuple documented at the top of the file as:

`<mux_reg conf_reg input_reg mux_mode input_val>`

Important structural properties visible in the file:

- `mux_reg` and `conf_reg` are per-pad register offsets.
- `input_reg` is either `0x0000` when no daisy/input select is needed or a nonzero offset when the selected function needs an input path programmed.
- `mux_mode` selects the alternate function on the pad.
- `input_val` selects the daisy/input route for shared inputs.

The macro naming scheme is effectively the public API:

- `MX7D_PAD_LPSR_*` covers low-power state retention pads.
- `MX7D_PAD_GPIO*`, `MX7D_PAD_EPDC_*`, `MX7D_PAD_ENET*` and similar families map pad groups to alternate peripherals.
- Suffixes after `__` identify the selected function, such as `GPIO`, `UART`, `I2C`, `PWM`, `ENET`, `USB_OTG`, `FLEXCAN`, `LCD`, `QSPI`, and `KPP`.

## Control flow
There is no runtime control flow in this file. The effective control flow happens later when DTS code references one of these macros inside `fsl,pins`-style pinctrl arrays:

1. A board DTS chooses one macro per pad/function combination.
2. The C preprocessor expands that symbolic name into the numeric tuple.
3. The device-tree compiler emits those cells into the DTB.
4. The i.MX pinctrl driver consumes the tuple and programs mux, pad control, and optional input select registers.

Within the file itself, the only logic is organizational: multiple macros repeat the same pad name with different suffixes so that one physical pad can be routed to several alternate functions.

## Dependencies
Direct dependencies visible from the file are minimal:

- Standard C preprocessor support for `#define`, include guards, and comments.
- A consumer that understands the 5-cell tuple layout exactly as documented.
- Device-tree source files that include or indirectly reference this binding header.

The header does not include other files and declares no C types or functions.

## Integration points
The main integration point is Linux device-tree pinctrl data for i.MX7D boards. This file is designed to be consumed by DTS or DTSI board descriptions that need symbolic pin definitions for peripherals such as:

- UART and I2C controller nodes
- Ethernet and USB nodes
- SD/MMC, QSPI, LCD, EPDC, keypad, watchdog, timer, and CAN configurations
- GPIO fallback mappings for pads otherwise assigned to dedicated controllers

The presence of many nonzero `input_reg`/`input_val` pairs shows that integration is not limited to mux selection; consumers must also honor daisy-chain input routing for receive-capable signals like UART RX, I2C lines, ENET refs, and USB ID/OC signals.

## Risks
Several risks are apparent from the table format:

- The numeric tuples are positional. Any consumer that assumes a different cell order will silently misprogram pads.
- Pads have many alternate definitions, so selecting the wrong macro can create hard-to-debug peripheral conflicts.
- `input_reg = 0x0000` is overloaded to mean “no input select programming required”; misinterpreting that as a real register would be unsafe.
- LPSR pads and regular pads use different register ranges, which suggests special handling or at least careful matching in board files.
- The file is large and repetitive, so manual edits are error-prone even when names look mechanically generated.

## Test/build signals
Build signal from the file itself is limited to successful preprocessing and DT compilation when macros are referenced correctly. There are no self-tests, assertions, or compile-time validation helpers in the header. Practical signals a downstream build would rely on are:

- DTS compilation succeeds with the expected macro names.
- Pinctrl tuples have the expected 5-cell shape for the i.MX7D pinctrl binding consumer.
- Runtime board bring-up confirms that muxed peripherals and daisy-selected inputs behave as intended.
