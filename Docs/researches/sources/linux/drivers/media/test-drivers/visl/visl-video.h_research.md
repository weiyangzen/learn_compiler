# Research: sources/linux/drivers/media/test-drivers/visl/visl-video.h

## Purpose
`visl-video.h` declares the public video/ioctl/queue interface for VISL. It lets the core driver use the video implementation without exposing the internal ioctl and vb2 helper functions.

## Important APIs/Data Structures
The header exports `visl_ioctl_ops`, the codec control bundles declared in `visl-core.c`, and the functions `visl_queue_init()`, `visl_set_default_format()`, and `visl_request_validate()`.

## Control Flow
The core driver includes this header, attaches `visl_ioctl_ops` to the video device template, calls `visl_set_default_format()` during file open, passes `visl_queue_init()` into mem2mem context creation, and uses `visl_request_validate()` through media device request operations.

## Dependencies
It depends on V4L2 mem2mem declarations and VISL core types from `visl.h`. The implementations live primarily in `visl-video.c`, with control bundle definitions in `visl-core.c`.

## Integration Points
The header is shared by `visl-core.c` and `visl-video.c`. It is the boundary between device registration and the format/queue/request layer.

## Risks
Any new codec control bundle or exported video operation must be declared here if it is consumed across source files. Header mismatch would appear as build failures or stale external declarations.

## Test/Build Signals
Build signals are successful compilation of VISL core and video objects with no missing declarations. Runtime behavior is indirectly validated through video-node ioctl, queue, and request tests.
