# Research: sources/linux/arch/arm64/boot/dts/renesas/rzg3s-smarc-switches.h

## Purpose
This header captures the assumed physical switch positions for the Renesas RZ/G3S SMARC module and carrier board. It lets DTS files describe board routing choices symbolically instead of duplicating hard-coded switch states.

## Important APIs/data structures
It defines `SW_OFF` and `SW_ON`, then binds specific board switches such as `SW_CONFIG2`, `SW_CONFIG3`, and `SW_OPT_MUX4` to one of those states. The comments are part of the contract because they explain what hardware routing each switch position selects.

## Control flow
There is no runtime control flow. DTS preprocessing uses these macros to choose how board fragments describe SD, SCIF/SSI/IRQ, or SER0 routing.

## Dependencies
The header depends on the board actually being assembled with the documented switch defaults. It also depends on DTS authors including it when they want the symbolic board-routing defaults.

## Integration points
It integrates with Renesas SMARC board DTS files, especially nodes that describe SD card routing and serial/UART multiplexing between PMOD and M.2.

## Risks
The biggest risk is divergence between the documented default switch positions and a real board population or user-modified switch state. In that case the DTS can be correct relative to the header but wrong for the hardware in hand.

## Test/build signals
Compile-time validation is trivial. Runtime validation comes from the peripherals named in the comments: wrong switch assumptions show up as missing storage, missing serial paths, or dead PMOD/M.2 signal routes.
