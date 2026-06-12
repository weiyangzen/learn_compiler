# Research: sources/linux/include/linux/init_ohci1394_dma.h

## Purpose
Declares early boot support for OHCI-1394 DMA initialization control.

## Important APIs/Data Structures
Exports `init_ohci1394_dma_early` initdata and `init_ohci1394_dma_on_all_controllers()`.

Representative prototypes/inlines: `extern void __init init_ohci1394_dma_on_all_controllers(void);`.

## Control Flow
Early boot code can set the flag and invoke controller initialization before normal driver probing.

## Dependencies
- Configuration gates observed: `CONFIG_PROVIDE_OHCI1394_DMA_INIT`.

## Integration Points
Tied to init annotations and FireWire/OHCI controller setup paths.

## Risks
This is early-boot code, so ordering and initdata lifetime matter. Calling after init memory is freed would be invalid.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
