# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/csi2.h

## Purpose
This header declares the RP1 CSI-2 DMA device state, pad layout, channel modes, compression modes, error table indexes, and helper functions used by the main CFE driver.

## Important APIs/data structures
`CSI2_NUM_CHANNELS` is four, with one sink pad and four source pads. `enum csi2_mode` selects normal, remap, compressed, or FE-streaming channel behavior. `enum csi2_compression_mode` selects hardware compression encoding. `struct csi2_device` contains the parent V4L2 device, MMIO base, embedded `struct dphy_data`, bus metadata, per-channel line counts, pads, subdev, and protected discard/overflow counters.

## Control flow
The header has no executable flow. `cfe.c` fills the device bases and parent pointers, calls `csi2_init()` at probe, then uses the declared helpers during streaming and interrupt dispatch. `csi2.c` implements the declarations.

## Dependencies
It includes debugfs, I/O, V4L2 device/subdev, and the local DPHY header. Function declarations use DMA addresses and V4L2/media types available through those includes and transitive kernel headers.

## Integration points
This file is the interface between the top-level CFE scheduler and the CSI-2 hardware block. It lets `cfe.c` set per-channel buffers, compression, channel modes, RX state, and ISR processing without exposing register details.

## Risks
Changing pad counts or channel counts requires coordinated media graph changes in `cfe.c`. Compression and mode enum values are programmed into hardware fields, so numeric changes must match hardware definitions. Error table dimensions must match the implementation's discard accounting.

## Test/build signals
Compilation of `cfe.c` and `csi2.c` validates the API. Runtime media graph inspection should show one CSI2 sink and four source pads, and streaming should exercise the declared start/stop/buffer functions without unresolved state assumptions.
