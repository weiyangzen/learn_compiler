# Research: sources/linux/drivers/media/platform/samsung/s3c-camif/camif-core.h

## Purpose
This header defines the shared CAMIF driver model used by the platform core, capture/video-node logic, and MMIO register helpers. It centralizes constants, format descriptors, device/path state, queue helpers, and cross-file prototypes.

## Important APIs/Data Structures
Key constants include driver name, default dimensions, maximum dimensions, scaler ratio, stop timeout, SoC IP revision IDs, video path IDs, and state bits such as `ST_VP_RUNNING`, `ST_VP_STREAMING`, `ST_VP_ABORTING`, and `ST_VP_CONFIG`. Major structs are `camif_fmt`, `camif_frame`, `camif_scaler`, `s3c_camif_variant`, `camif_vp`, `camif_dev`, `camif_addr`, and `camif_buffer`.

## Control Flow
The header does not execute logic beyond inline queue operations. Its active control contribution is the list manipulation API for active and pending buffer queues, including add/pop/peek helpers that update `active_buffers` when buffers are scheduled or completed.

## Dependencies
It includes Linux platform, IRQ, spinlock, V4L2, media entity, controls, video device, videobuf2, and the S3C CAMIF platform-data interface. It is included by both `camif-capture.c` and `camif-regs.c`, so changes here affect most of the driver.

## Integration Points
`camif-core.c` fills `camif_dev` and variant fields, `camif-capture.c` mutates queue/state/video/subdev fields, and `camif-regs.c` consumes output format, scaler, crop, and variant fields to program registers. The exported prototypes form the boundary between these files.

## Risks
The state bit contract is implicit and shared across IRQ, stream start/stop, and deferred configuration. Inline queue helpers assume non-empty lists and correct locking by callers. Format flags and variant limits must stay consistent with register capabilities.

## Test/Build Signals
Compilation of all CAMIF objects is the primary signal because this header is widely included. Runtime validation comes indirectly through stream setup, buffer rotation, scaler configuration, and media graph registration using the shared structs.
