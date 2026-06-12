# Research: sources/linux/arch/arm64/boot/dts/freescale/imx952-pinfunc.h

## Purpose
This header defines i.MX952 pin multiplexing constants for device-tree pinctrl configurations. It encodes each pad/function choice as a five-cell tuple used by the NXP pinctrl binding.

## Important APIs/data structures
The file contains 728 macro definitions across 867 lines. Each exported symbol has the shape:

- `IMX952_PAD_<pad_name>__<function_name>`

Each macro expands to the documented tuple:

- `<mux_reg conf_reg input_reg mux_mode input_val>`

Patterns visible in the declarations:

- Pads expose alternates for GPIO, UART, I2C, SPI, CAN, SAI/AUDMIX, USDHC, timer/GPT, USB/HSIO, JTAG/debug, and PDM-related signals.
- Many signal names are qualified by mix domains such as `WAKEUPMIX_TOP`, `AONMIX_TOP`, `HSIOMIX_TOP`, and `AUDMIX`.
- Some entries carry concrete input select registers, while output-only or non-daisy selections use `0x0000`.
- `input_val` is used to choose among alternate daisy routes for shared peripheral inputs.

## Control flow
The file has no executable logic. Its declarative flow is:

1. DTS pinctrl groups reference `IMX952_PAD_*` macros.
2. Preprocessing substitutes the five numeric cells.
3. The runtime pinctrl driver programs mux/config/input registers based on those values.

Within the file, the data is organized by pad, which makes each pad a local switchboard of mutually exclusive functions.

## Dependencies
- No direct includes.
- Depends on the i.MX pinctrl binding expecting five-cell entries in DTS.
- Depends on the matching pinctrl driver and hardware register layout for the tuple fields to stay accurate.

## Integration points
- Board DTS files defining pin groups for peripherals on i.MX952 systems.
- Runtime pinctrl code that translates the tuples into register writes.
- Wakeup, audio, storage, USB, networking, and debug subsystems whose physical routing is selected through these macros.

The presence of mix-qualified signal names indicates tight coupling to the SoC’s internal block partitioning, not just external pad naming.

## Risks
- Incorrect tuple values can produce runtime misrouting without any compile-time warning.
- The large flat macro set is difficult to audit manually and is susceptible to generation or copy/paste errors.
- Domain-qualified naming differs slightly from i.MX95 conventions, so cross-porting entries between headers is risky.
- DTS authors can choose valid macros that are electrically or board-wise incompatible; the header does not encode those constraints.

## Test/build signals
- Syntax-level validation comes from preprocessing and DT compilation.
- Hardware validation is the real signal, especially for pins with input daisy selection or multiplexed USB/HSIO behavior.
- The file closes cleanly and covers pad definitions through late SAI1 and watchdog-related entries, which suggests a complete SoC binding slice.
