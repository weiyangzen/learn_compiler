# Research: sources/linux/drivers/usb/musb/Kconfig

## Purpose
This Kconfig file exposes the MUSB HDRC driver, role selection, platform glue choices, and DMA backend choices. It determines which core, host, gadget, glue, and DMA source files are built together.

## Important APIs and Data Structures
Key symbols are `USB_MUSB_HDRC`, role choices `USB_MUSB_HOST`, `USB_MUSB_GADGET`, and `USB_MUSB_DUAL_ROLE`, platform symbols such as `USB_MUSB_DA8XX`, `USB_MUSB_DSPS`, `USB_MUSB_JZ4740`, `USB_MUSB_MEDIATEK`, and `USB_MUSB_POLARFIRE_SOC`, plus DMA symbols `MUSB_PIO_ONLY`, `USB_INVENTRA_DMA`, `USB_TI_CPPI41_DMA`, `USB_TUSB_OMAP_DMA`, and `USB_UX500_DMA`.

## Control Flow
The file first gates all MUSB options behind `USB_MUSB_HDRC`, then forces one role choice based on available host and gadget frameworks. It then presents platform glue options with architecture, OF, PHY, and role dependencies. Finally it presents DMA options only when `MUSB_PIO_ONLY` is not selected.

## Dependencies
Dependencies include USB host and gadget framework symbols, `HAS_IOMEM`, `HAS_DMA`, platform architecture symbols, OF/OF_IRQ, transceiver and PHY selections, role switch support, and DMA engine support for CPPI41.

## Integration Points
The selected symbols feed `drivers/usb/musb/Makefile` object selection. They also affect conditional code in `musb_core.c`, `musb_dma.h`, platform glue files, and DMA implementations by enabling role-specific, debugfs, and DMA code paths.

## Risks
Invalid symbol combinations can leave the core without required role support or DMA callbacks. Some glue drivers depend on specific PHY or role switch infrastructure. The file comments note that only one I/O/DMA scheme should be enabled, so configuration drift can produce ambiguous builds or missing runtime operations.

## Test and Build Signals
Build signals include `musb-hdrc` building as built-in or module with the selected host/gadget objects and exactly the desired glue/DMA objects. Configuration tests should cover PIO-only, Inventra DMA, CPPI41 DMA, host-only, gadget-only, and dual-role combinations for platforms that advertise those modes.
