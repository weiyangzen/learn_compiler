# Research: sources/linux/drivers/media/pci/mgb4/mgb4_vout.c

## Purpose
`mgb4_vout.c` implements MGB4 V4L2 video output devices for FPGA output channels.

## Important APIs/Data Structures
The exported lifecycle is `mgb4_vout_create` and `mgb4_vout_free`. Internals include per-channel configs, serializer board info/config tables, V4L2 DV timing capability, vb2 queue ops, output ioctls, file ops, DMA work, IRQ handler, FPGA/serializer initialization, debugfs, and sysfs attribute attachment.

## Control Flow
Create allocates a VOUT device, initializes serializer and FPGA state, configures V4L2/vb2 output queue, requests IRQ, creates sysfs/debugfs, and registers the video device. Queue ops validate output buffer sizes, enqueue buffers, and start/stop streaming. DMA work sends queued buffers to the FPGA using the MGB4 DMA helper and completes vb2 buffers. Ioctls expose format, output selection, frame intervals, parameters, and DV timings. Free unregisters and releases all resources.

## Dependencies
It depends on V4L2/vb2, DMA-SG, MGB4 DMA/CMT/I2C/register/sysfs/core helpers, IRQ, and debugfs APIs.

## Integration Points
Created by core only when module type supports outputs. Output sysfs controls and possible VIN loopback source selection interact with this state.

## Risks
Invalid timing or pixel clock settings can produce bad output. DMA timeout or queue starvation affects streaming. Changes while busy must be rejected to avoid corrupting active output.

## Test/Build Signals
Runtime signals include output `/dev/video*` nodes, valid `VIDIOC_*` behavior, completed output streaming, correct serializer setup, sysfs timing controls, and clean removal.
