# Research: sources/linux/drivers/media/platform/qcom/iris/iris_power.h

## Purpose
This header exposes the power-scaling entry point used by stream and qbuf paths.

## Important APIs/data structures
It forward-declares `struct iris_inst` and declares `int iris_scale_power(struct iris_inst *inst)`.

## Control flow
There is no control flow in the header. The implementation resumes runtime PM as needed, computes clock frequency, and votes interconnect bandwidth.

## Dependencies
The header deliberately avoids including full core or instance definitions. Callers must already have visibility into V4L2/instance types as needed.

## Integration points
`iris_vb2.c`, `iris_vdec.c`, and `iris_venc.c` include this header to scale resources before stream processing or firmware queueing.

## Risks
Only one API is exposed, so all callers share the same power-scaling policy. Misuse before formats or queues are initialized can produce weak or zero votes.

## Test/build signals
Build coverage catches missing prototype usage. Runtime power tests should ensure every stream/qbuf path that can submit firmware work calls this function at the right time.
