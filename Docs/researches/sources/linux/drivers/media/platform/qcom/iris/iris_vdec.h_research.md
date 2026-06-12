# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vdec.h

## Purpose
This header declares the decoder-specific Iris API used by the generic V4L2 and vb2 layers.

## Important APIs/data structures
It declares initialization, enum/try/set format, format validation, event subscription, source-change notification, stream-on for input/output planes, qbuf handling, and decoder START/STOP command helpers.

## Control flow
There is no header control flow. Implemented functions in `iris_vdec.c` are selected by generic dispatchers when `inst->domain == DECODER`.

## Dependencies
The header forward-declares `struct iris_inst` and uses V4L2 structures in prototypes, requiring surrounding includes for V4L2 types.

## Integration points
Included by `iris_vidc.c` for ioctl dispatch and by `iris_vb2.c` for stream/qbuf dispatch.

## Risks
The API boundary assumes callers hold `inst->lock` for operations that mutate formats, state, or queues. Calling decoder APIs on encoder instances would corrupt domain assumptions.

## Test/build signals
Build signals are prototype agreement. Runtime signals are successful decoder open, format negotiation, stream-on, qbuf, DRC, and drain command paths.
