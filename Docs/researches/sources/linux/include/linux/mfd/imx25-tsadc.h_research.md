# Research: sources/linux/include/linux/mfd/imx25-tsadc.h

## Purpose
This header defines shared state and register constants for the i.MX25 touchscreen/ADC MFD. It covers the top-level TSC control/status block and the two ADC queues used by touchscreen and general conversion paths.

## Important APIs/Data Structures
`struct mx25_tsadc` holds the regmap, IRQ domain, and clock. Register macros define top-level `TGCR`, `TGSR`, `TICR`, queue FIFO/control/status/mask registers, item registers, and per-item config registers. Bit macros cover clock/power/reset, queue reset and modes, FIFO state, IRQ/DMA masks, conversion item routing, reference selection, and FIFO data/id extraction.

## Control Flow
The parent driver enables the clock, configures top-level ADC power/reference state, sets queue items, unmasks relevant IRQs, and dispatches queue interrupts through the IRQ domain to touchscreen or ADC children.

## Dependencies
The header forward-declares `regmap` and `clk` and assumes bit macros such as `BIT()` and `GENMASK()` are included by users.

## Integration Points
Touchscreen and IIO/ADC code share the parent `mx25_tsadc` state. Queue config macros integrate channel selection, touchscreen plate drive state, and conversion result parsing.

## Risks
Queue item packing changes shifts for item IDs above seven; incorrect use of `MX25_ADCQ_ITEM()` can write the wrong nibble. Power-mode, reset, and IRQ masks are closely coupled and can leave queues stuck or noisy.

## Test/Build Signals
Build signals are touchscreen/ADC drivers compiling with queue macros. Runtime signals include clock enable, IRQ delivery, FIFO data IDs matching configured items, and plausible ADC/touchscreen readings.
