# Research: sources/linux/drivers/media/pci/mgb4/mgb4_vout.h

## Purpose
`mgb4_vout.h` defines MGB4 video-output channel structures and lifecycle declarations.

## Important APIs/Data Structures
It defines `struct mgb4_vout_regs`, `struct mgb4_vout_config`, and `struct mgb4_vout_dev`. The device structure holds core pointer, V4L2 and video_device objects, vb2 queue, locks, buffer list, DMA work, width/height/frequency/padding state, serializer I2C client, config pointer, and optional debugfs register descriptors. It declares `mgb4_vout_create` and `mgb4_vout_free`.

## Control Flow
Core creates VOUT devices for module variants with output support. The structures carry state through V4L2 ioctls, sysfs timing changes, streaming DMA, IRQ handling, and teardown.

## Dependencies
It depends on V4L2, videobuf2, debugfs, and MGB4 I2C types.

## Integration Points
Shared by `mgb4_vout.c`, output sysfs, CMT, and core code.

## Risks
Register-layout fields must match FPGA offsets. Cached timing fields must stay synchronized with register programming and V4L2-visible values.

## Test/Build Signals
Build signal is correct type sharing across VOUT files; runtime signal is stable output device creation, streaming, and sysfs/debugfs access.
