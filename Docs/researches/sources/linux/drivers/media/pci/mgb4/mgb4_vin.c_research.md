# Research: sources/linux/drivers/media/pci/mgb4/mgb4_vin.c

## Purpose
`mgb4_vin.c` implements MGB4 V4L2 video capture devices for FPGA video input channels.

## Important APIs/Data Structures
The exported lifecycle is `mgb4_vin_create` and `mgb4_vin_free`. Internals include per-channel configs, serializer/deserializer setup data, vb2 queue ops, V4L2 ioctl/file ops, DMA and error work handlers, IRQ handlers, debugfs register views, and sysfs attribute attachment.

## Control Flow
Create allocates/initializes `struct mgb4_vin_dev`, configures V4L2/vb2 state, initializes deserializer/I2C and FPGA registers, requests channel IRQs, attaches sysfs/debugfs, and registers the video device. Queue setup validates buffer sizes from current timings; streaming queues buffers, handles DMA completion work, returns buffers, and stops cleanly. Ioctls expose format, input, frame interval, and DV timings behavior. Free unregisters video/sysfs/debugfs, releases IRQ/I2C resources, and drains buffers/work.

## Dependencies
It depends on V4L2, videobuf2 DMA-SG, DMAengine helper code, MGB4 registers/CMT/I2C/sysfs/core, and IRQ/debugfs APIs.

## Integration Points
Created by `mgb4_core.c` for each input channel; used by VOUT loopback/source logic and sysfs input controls.

## Risks
Streaming correctness depends on buffer sizing, timing detection, DMA completion, and error IRQ handling. Format/timing changes while busy must be blocked.

## Test/Build Signals
Runtime signals include `/dev/video*` capture nodes, successful `VIDIOC_*` negotiation, stable streaming, correct error reporting, sysfs controls, and debugfs registers.
