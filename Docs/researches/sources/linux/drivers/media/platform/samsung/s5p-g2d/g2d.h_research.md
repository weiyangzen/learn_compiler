# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/g2d.h

## Purpose
This header defines the shared G2D driver structures and hardware-helper prototypes.

## Important APIs/Data Structures
`struct g2d_dev` contains V4L2 device state, mem2mem device, video device, locks, MMIO base, clocks, current context, variant, and IRQ. `struct g2d_frame` describes dimensions, crop offsets, format, stride, bounds, and buffer size. `struct g2d_ctx` stores per-file mem2mem handle, input/output frames, controls, ROP, and flip. `struct g2d_fmt` maps fourcc to depth and hardware format; `struct g2d_variant` carries hardware revision.

## Control Flow
The header itself has no runtime control flow. It defines the data passed from V4L2 negotiation in `g2d.c` into MMIO programming in `g2d-hw.c`.

## Dependencies
It includes platform-device and V4L2 control/device headers. It depends on `dma_addr_t`, V4L2 file handles, controls, mutex/spinlock users, clocks, and mem2mem framework types included through those headers.

## Integration Points
`g2d.c` allocates and mutates these structs, while `g2d-hw.c` consumes them to program registers. The function prototypes form the core/hardware boundary.

## Risks
The shared `g2d_frame` fields must remain internally consistent: width/height, crop, right/bottom, stride, and size are set in different ioctls but consumed together during `device_run()`. Variant revision drives register programming paths.

## Test/Build Signals
The header is validated by compiling both G2D objects. Runtime validation is indirect through correct mem2mem job setup and hardware helper calls.
