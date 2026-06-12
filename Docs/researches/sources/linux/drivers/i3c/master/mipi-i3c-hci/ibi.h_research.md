# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/ibi.h

## Purpose
This header defines common In-Band Interrupt status descriptor fields and provides a helper to resolve IBI target addresses to I3C device descriptors.

## Important APIs/Data Structures
IBI descriptor fields include `IBI_ERROR`, `IBI_LAST_STATUS`, `IBI_CHUNKS`, `IBI_TARGET_ADDR`, and `IBI_DATA_LENGTH`. `i3c_hci_addr_to_dev()` scans the controller bus for a device whose dynamic address matches the IBI address.

## Control Flow
PIO and DMA IBI handlers decode status words with these masks, then call `i3c_hci_addr_to_dev()` before allocating or submitting an IBI slot through the I3C core.

## Dependencies
The helper depends on `struct i3c_hci`, `i3c_master_get_bus()`, and `i3c_bus_for_each_i3cdev()` from the I3C master core.

## Integration Points
`pio.c` and `dma.c` include this header for IBI descriptor parsing and target lookup. Core IBI enable/disable paths set DAT flags that influence whether these handlers see device IBIs.

## Risks
The address lookup is a linear scan of bus devices, which is acceptable for small I3C buses but not constant-time. IBI status field interpretation must match the active transport descriptor format; DMA and PIO process multi-segment payloads differently.

## Test/Build Signals
Build coverage comes from both transport backends. Runtime signals include correct IBI delivery to registered devices, graceful drops for unknown devices, and payload length enforcement in PIO and DMA handlers.
