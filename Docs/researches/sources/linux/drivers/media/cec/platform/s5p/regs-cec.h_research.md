# Research: sources/linux/drivers/media/cec/platform/s5p/regs-cec.h

## Purpose
This header defines the Samsung S5P/Exynos CEC register offsets and bit constants used by the S5P CEC helper implementation.

## Important APIs/Data Structures
It contains register offsets for status, IRQ mask/clear, logical address, divisors, TX control/status/buffers, RX control/status/buffers, and control registers. Bit and field definitions include reset controls, interrupt masks, TX/RX enable/reset bits, divider fields, and buffer/status layout.

## Control Flow
There is no runtime flow. The constants are consumed by `exynos_hdmi_cecctrl.c` to generate MMIO reads/writes and by the driver’s IRQ/control paths indirectly through those helpers.

## Dependencies
It depends only on kernel bit macro support where included by C files. It is hardware-specific and assumes the S5P CEC register layout.

## Integration Points
The header is included by the listed S5P CEC C files. It anchors the integration between symbolic driver operations such as mask/unmask or reset and the actual MMIO offsets.

## Risks
Incorrect offsets or bit definitions directly corrupt hardware programming. Because this is a pure constants header, errors are unlikely to be caught by compilation unless names are missing; they show up as runtime hardware failures.

## Test/Build Signals
Compile success confirms symbol availability. Runtime signals include sensible IRQ status values, successful logical address programming, and TX/RX buffers matching the expected CEC bytes.
