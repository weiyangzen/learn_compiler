# Research: sources/linux/drivers/media/test-drivers/vim2m.c

## Purpose
This file implements a virtual V4L2 memory-to-memory device used to test the mem2mem framework. It exposes a video node that accepts OUTPUT buffers, produces CAPTURE buffers, and copies/transforms frame data through the v4l2-mem2mem scheduling path.

## Important APIs/Data Structures
- Driver globals and module parameters configure device count, debug level, and multiplanar behavior.
- Device/context structures hold the V4L2 device, video device, m2m device, mutexes/spinlocks, queue data, format state, colorspace metadata, and sequence counters.
- Queue data structures track width, height, bytesperline, sizeimage, and active pixel format for source and destination queues.
- V4L2 file operations, ioctl operations, vb2 queue operations, and `v4l2_m2m_ops` form the public behavior.
- Job callbacks manage transaction readiness, aborts, device_run execution, and completion.

## Control Flow
Module initialization registers one or more platform-backed virtual devices and video nodes. Opening the node creates a per-file m2m context and default queue formats. Userspace negotiates formats, requests buffers, queues OUTPUT and CAPTURE buffers, and starts streaming. The mem2mem core schedules jobs when both queues have buffers; `device_run` processes one pair and completes them, updating sequence/timestamps and returning buffers through vb2. Release tears down the m2m context and unregister paths clean up devices.

## Dependencies
The file depends on V4L2 core, videobuf2, v4l2-mem2mem, media-device helpers, platform-device APIs, and kernel locking/allocation primitives. It is standalone within `test-drivers` but uses standard media framework contracts heavily.

## Integration Points
Userspace sees a V4L2 mem2mem video node for compliance and framework tests. Kernel integration is through `v4l2_m2m_init`, vb2 queues, media controller registration when enabled, and platform driver/device registration. It complements other virtual drivers by exercising mem2mem paths rather than sensor/capture topology paths.

## Risks
Queue state must remain synchronized across ioctl, vb2, and m2m callbacks. Format negotiation has to keep source/destination sizes and bytesperline valid for both single- and multiplanar modes. Lock ordering between mutexes and spinlocks matters during queueing and job completion. Since it is a test driver, behavior that is too permissive or too artificial can hide framework regressions.

## Test/Build Signals
Build signals include successful compilation of the `vim2m` module. Runtime signals include `v4l2-compliance` passing mem2mem tests, successful streaming with paired OUTPUT/CAPTURE queues, correct buffer sequence/timestamp updates, and clean module unload after open/stream/close cycles.
