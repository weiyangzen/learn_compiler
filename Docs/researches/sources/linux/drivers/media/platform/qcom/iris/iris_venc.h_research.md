# Research: sources/linux/drivers/media/platform/qcom/iris/iris_venc.h

## Purpose
This header declares the encoder-specific Iris API used by the generic V4L2 and vb2 layers.

## Important APIs/data structures
It exposes encoder instance initialization, enum/try/set format, format validation, event subscription, selection/crop setting, stream parameters get/set, stream-on for both planes, qbuf handling, and START/STOP command helpers.

## Control flow
There is no header control flow. The generic V4L2 dispatch layer calls these functions only for encoder instances.

## Dependencies
The header forward-declares `struct iris_inst` and uses V4L2 structures in prototypes.

## Integration points
`iris_vidc.c` uses these declarations for ioctl dispatch. `iris_vb2.c` uses stream and qbuf callbacks for encoder queues.

## Risks
Like the decoder header, this API assumes caller-side locking and correct domain dispatch. The header guard differs from most Iris headers but is valid.

## Test/build signals
Build coverage checks prototype agreement. Runtime signals are successful encoder open, format/crop/rate ioctls, stream-on, qbuf, and drain command handling.
