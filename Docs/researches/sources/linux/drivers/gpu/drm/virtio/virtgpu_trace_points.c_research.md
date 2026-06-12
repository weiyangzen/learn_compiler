# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_trace_points.c

## Purpose
Instantiates virtio-gpu tracepoints declared in `virtgpu_trace.h`.

## Important APIs/Data Structures
Defines `CREATE_TRACE_POINTS` before including `virtgpu_trace.h`, causing tracepoint storage and generated functions to be emitted in this compilation unit.

## Control Flow
No explicit runtime control flow. Tracepoint registration is handled by the kernel trace infrastructure through generated code.

## Dependencies
Includes `virtgpu_drv.h` for required virtio-gpu declarations and `virtgpu_trace.h` for trace definitions.

## Integration Points
Listed in the virtio-gpu Makefile so tracepoints are linked into the module. Command queue code can reference the generated trace symbols.

## Risks
If omitted from the build, tracepoint declarations may compile but symbols will not be instantiated. Header dependency changes can affect trace generation.

## Test/Build Signals
Build/link success and presence of virtio-gpu trace events under tracing are the main signals.
