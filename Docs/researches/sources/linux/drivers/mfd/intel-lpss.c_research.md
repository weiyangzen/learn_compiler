# Research: sources/linux/drivers/mfd/intel-lpss.c

## Purpose
This is the shared Intel LPSS MFD core. It discovers the LPSS controller type from private capability registers, initializes reset/remap/LTR state, registers clocks, optionally creates an iDMA64 child, and creates the concrete I2C, UART, or SPI child device.

## Important APIs/Data Structures
`struct intel_lpss` stores platform info, controller type, private register mapping, clock handles, MFD cell, debugfs state, LTR cache, and suspend context. Static MFD cells describe `i2c_designware`, `dw-apb-uart`, `pxa2xx-spi`, and `idma64`. The private register definitions cover reset, LTR, remap address, SSP DMA behavior, and capability bits.

## Control Flow
`intel_lpss_probe()` validates resources, maps the private register block uncached, reads capabilities, selects a child cell, applies software node and conflict quirk data, initializes hardware, allocates an ID, registers clocks, exposes PM QoS latency tolerance, creates debugfs files, adds iDMA if present, and finally adds the host-controller child. Remove unwinds MFD children, debugfs, LTR, clocks, and IDA allocation.

## Dependencies
It depends on MFD core, clock provider/clkdev APIs, debugfs, PM QoS, runtime/system PM, IDA allocation, MMIO helpers, and the iDMA64 header.

## Integration Points
ACPI and PCI front ends provide `intel_lpss_platform_info`. Child controller drivers consume the MFD resources, IRQs, software nodes, and clock lookup created here.

## Risks
Clock tree registration is manually unwound and must stay ordered. Reset handling differs for UART to avoid suspend failures. Context save/restore covers all private registers, so register layout assumptions matter.

## Test/Build Signals
The file exports `intel_lpss_probe()`, `intel_lpss_remove()`, and `intel_lpss_pm_ops` in namespace `INTEL_LPSS`. Runtime signals include debugfs entries under `intel_lpss`, child device registration, iDMA fallback warnings only when DMA creation fails, and clean suspend/resume.
