# Research: sources/linux/drivers/media/pci/mgb4/mgb4_vin.h

## Purpose
`mgb4_vin.h` defines the MGB4 video-input channel structures and lifecycle declarations.

## Important APIs/Data Structures
It defines `struct mgb4_vin_regs`, `struct mgb4_vin_config`, and `struct mgb4_vin_dev`. The device structure contains MGB4 core pointer, V4L2 device/video_device, vb2 queue, locks, buffer list, DMA/error work, sequence counter, DV timings, frequency range, padding, deserializer I2C client, config pointer, and optional debugfs register metadata. It declares `mgb4_vin_create` and `mgb4_vin_free`.

## Control Flow
Core creates one VIN device per configured input. The structures carry state through queue setup, streaming, DMA work, IRQ handling, sysfs, and teardown.

## Dependencies
It depends on V4L2, videobuf2, debugfs, and MGB4 I2C types.

## Integration Points
Shared by `mgb4_vin.c`, input sysfs, CMT, and core code.

## Risks
The register layout structure must match FPGA offsets. Locking fields must be used consistently to protect queue and video state.

## Test/Build Signals
Build signal is correct type sharing across VIN-related files; runtime signal is stable capture device state and debugfs/sysfs access.
