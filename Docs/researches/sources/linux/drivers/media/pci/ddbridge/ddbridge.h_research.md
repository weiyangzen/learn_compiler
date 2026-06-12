# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge.h

## Purpose
`ddbridge.h` is the primary shared header for the Digital Devices DDBridge driver. It defines driver versioning, limits, register map abstractions, board metadata, DMA, DVB, CI, I2C, port, LNB, interrupt, link, and device state.

## Important APIs/Data Structures
Important types include `struct ddb_regset`, `struct ddb_regmap`, `struct ddb_ids`, `struct ddb_info`, `struct ddb_dma`, `struct ddb_dvb`, `struct ddb_ci`, `struct ddb_io`, `struct ddb_i2c`, `struct ddb_port`, `struct ddb_lnb`, `struct ddb_irq`, `struct ddb_link`, and `struct ddb`. It defines board type constants, tuner/CI type constants, TS quirk flags, maximum counts, and exported core function prototypes.

## Control Flow
The header has no executable control flow, but it defines the object graph used at runtime: a `struct ddb` owns links, ports, I2C controllers, inputs, outputs, DVB adapters, and DMA objects; ports point to input/output objects and DVB state; links hold board info, IDs, IRQ slots, flash/LNB/temp state.

## Dependencies
It includes many kernel and media headers: PCI, I2C, interrupt, mutex, completion, workqueue, DMA, DVB demux, DVB frontend, DVB net, CA EN50221, and ringbuffer APIs.

## Integration Points
Every DDBridge C file includes this header. The PCI probe layer allocates `struct ddb`; core code fills ports and media state; I2C/MCI/MAX/SX8 support uses the shared structures; external media subsystem callbacks store pointers back into these objects.

## Risks
Because this header exposes many internal fields, changes can ripple across all driver modules. Array limits such as `DDB_MAX_INPUT`, `DDB_MAX_OUTPUT`, and `DMA_MAX_BUFS` must match hardware and allocation logic. Port and tuner type constants encode decisions used in multiple switch statements.

## Test/Build Signals
Build failures across DDBridge files are the main signal for incompatible changes. Runtime validation is broad: all submodules must agree on structure layout, port indexing, DMA ownership, and link/register map metadata.
