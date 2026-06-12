# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vidc.h

## Purpose
This header exposes the generic Iris V4L2 front-end entry points.

## Important APIs/data structures
It declares `iris_init_ops(struct iris_core *core)`, `iris_open(struct file *filp)`, and `iris_close(struct file *filp)`.

## Control flow
There is no header control flow. The implementation installs static V4L2/vb2 ioctl tables and handles file open/release.

## Dependencies
It forward-declares `struct iris_core` and uses `struct file`, which must be visible to callers through Linux file/V4L2 includes.

## Integration points
`iris_probe.c` calls `iris_init_ops()` before video-device registration and uses `iris_open`/`iris_close` through the installed file operations.

## Risks
Only the generic entry points are exposed; domain-specific behavior is hidden behind dispatch. Include-order assumptions around `struct file` can affect standalone inclusion.

## Test/build signals
Build coverage checks file operation prototype compatibility. Runtime signals are video-device open/release and successful operation-table installation during probe.
