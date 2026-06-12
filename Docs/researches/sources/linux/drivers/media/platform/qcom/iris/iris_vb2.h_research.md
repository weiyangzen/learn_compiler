# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vb2.h

## Purpose
This header declares Iris videobuf2 callback functions.

## Important APIs/data structures
It exposes buffer initialization, queue setup, start/stop streaming, buffer prepare, output validation, and buffer queue callbacks matching `struct vb2_ops`.

## Control flow
There is no header control flow. The implementation in `iris_vb2.c` routes operations to decoder or encoder code based on `inst->domain`.

## Dependencies
The prototypes use `struct vb2_buffer`, `struct vb2_queue`, and `struct device`; callers must include V4L2/vb2 headers before or alongside this header.

## Integration points
`iris_vidc.c` assigns these functions to `iris_vb2_ops`, which is then used by both source and destination mem2mem queues.

## Risks
The API is callback-shaped and depends on vb2 lock/priv setup being correct. Incorrect queue `drv_priv` or type setup will break all callback assumptions.

## Test/build signals
Build coverage checks prototype agreement with vb2 ops. Runtime signals are successful queue creation, buffer allocation, stream-on/off, and qbuf/dqbuf operation.
