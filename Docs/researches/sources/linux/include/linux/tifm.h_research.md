# Research: sources/linux/include/linux/tifm.h

## Purpose
Defines the Texas Instruments FlashMedia adapter, socket device, driver, register, DMA, and helper interface.

## Important APIs/Data Structures
Host and socket register offsets cover interrupt, DMA, FIFO, MMC/SD, MemoryStick, and FIFO access regions. Bit macros describe control, power, socket state, FIFO, and DMA flags. Structures include `tifm_device_id`, `tifm_dev`, `tifm_driver`, and `tifm_adapter`. APIs allocate/add/remove/free adapters and devices, register drivers, eject media, map/unmap scatterlists, queue work, and get/set driver data.

## Control Flow
PCI adapter code allocates an adapter with socket slots, detects media, allocates `tifm_dev` sockets, and binds protocol drivers by card type. Interrupt and workqueue paths trigger card and data events; DMA helpers map transfer scatterlists.

## Dependencies
The header depends on spinlocks, interrupts, delays, PCI, workqueues, completions, scatterlists, and device core declarations.

## Integration Points
FlashMedia host drivers, MMC/SD and MemoryStick socket drivers, PCI device code, DMA mapping, and workqueue-driven media switching use this interface.

## Risks
Register constants are hardware-specific. Socket callbacks may run from interrupt-related paths and need locking. Flexible `sockets[]` allocation requires correct adapter sizing.

## Test/Build Signals
Build TI FlashMedia host and socket drivers. Hardware tests should cover card insertion/removal, interrupt handling, DMA map/unmap, eject callbacks, and multi-socket adapters.
