# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc.h

## Purpose
This header defines the shared RZ/V2H(P) IVC driver contract: register offsets, format limits, pad indices, the central device state, and cross-file function prototypes.

## Important APIs/data structures
Important register definitions cover AXI RX plane count, pixel format, buffer addresses, dimensions, stride, blanking, issue/error controls, frame-manager context/stop/interrupts, and FIFO capacity registers. `struct rzv2h_ivc_format` binds V4L2 fourcc values to up to four media-bus codes and a CSI-2 data type. `struct rzv2h_ivc` stores device resources, video node, subdevice, queued/current buffers, active format, and locks.

## Control flow
The header does not execute logic but shapes the driver lifecycle. Probe code allocates and populates `struct rzv2h_ivc`; subdev initialization fills `ivc->subdev`; video initialization fills `ivc->vdev` and `ivc->format`; streaming and interrupts coordinate through `buffers.lock`, `spinlock`, `vvalid_ifp`, and the exported transfer/completion helpers.

## Dependencies
It depends on Linux clock, reset, mutex, spinlock, list, workqueue, V4L2, media entity, and vb2 types. It intentionally avoids including implementation-only register helpers beyond raw defines and prototypes.

## Integration points
This is the common include for `rzv2h-ivc-subdev.c`, `rzv2h-ivc-video.c`, and the device file that supplies `rzv2h_ivc_write()`, `rzv2h_ivc_update_bits()`, and interrupt/runtime resource handling.

## Risks
The fixed width/height ranges and resource count are global assumptions for all implementation files. Any register offset error propagates directly into streaming behavior. Buffer queue locking responsibilities are split across spinlocks, so callers must observe the documented lock contexts.

## Test/build signals
Compilation of all RZ/V2H IVC translation units is the primary build signal. Runtime signals include successful allocation of three clocks/resets, consistent pad counts, and no lockdep complaints around buffer transfer/completion paths.
