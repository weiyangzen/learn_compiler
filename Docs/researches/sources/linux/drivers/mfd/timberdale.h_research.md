# Research: sources/linux/drivers/mfd/timberdale.h

## Purpose

This header defines the Timberdale FPGA driver's version constraints, register offsets, BAR-relative child IP ranges, PCI IDs, IRQ numbers, GPIO pins, and DMA channel indices.

## Important APIs/Data Structures

- `DRV_VERSION`, `TIMB_SUPPORTED_MAJOR`, and `TIMB_REQUIRED_MINOR` define driver and supported FPGA firmware versions.
- `TIMB_REV_MAJOR`, `TIMB_REV_MINOR`, `TIMB_HW_CONFIG`, and `TIMB_SW_RST` define control registers.
- `TIMB_HW_CONFIG_SPI_8BIT` and hardware version masks define configuration interpretation.
- Offset/end macros define resource windows for I2C, SPI, UART, RDS, Ethernet, GPIO, control, interrupt controller, MOST, video, DMA, and SDHCI blocks.
- `IRQ_TIMBERDALE_*` enumerates 16 MSI-X interrupt slots.
- `DMA_*` macros enumerate DMA channel assignments.

## Control Flow

The header has no executable control flow. `timberdale.c` uses these constants during probe to validate firmware, map the control area, reset peripherals, create MFD resources, choose hardware configuration, and assign IRQ/DMA resources.

## Dependencies

The header is self-contained and guarded by `MFD_TIMBERDALE_H`. It assumes consumers include Linux resource and PCI headers as needed.

## Integration Points

The PCI driver uses the PCI vendor/device IDs for matching. Child-resource tables in `timberdale.c` are built from offset/end and IRQ macros here. DMA-capable child platform data uses the DMA channel constants.

## Risks

Incorrect offsets or IRQ numbering in this header misroutes child device MMIO or interrupts. The supported firmware macros hard-code a narrow compatibility range, so new FPGA images require deliberate driver updates. `INTCSIZE` is defined as `INTCEND - INTCOFFSET`, unlike other size macros that add one, so consumers must treat it carefully.

## Test/Build Signals

Build signals include successful inclusion by `timberdale.c`. Runtime validation is indirect: firmware version checks, child resource ranges, MSI-X IRQ mapping, DMA channel behavior, and SPI width selection all exercise constants from this header.
