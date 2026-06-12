# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_hw.h

## Purpose
This header declares Cedrus hardware-management entry points used by the core, queue, and codec paths.

## Important APIs/Data Structures
It declares engine control, destination format programming, runtime PM suspend/resume, hardware probe/remove, and watchdog functions. The signatures use `struct cedrus_ctx`, `struct cedrus_dev`, `struct v4l2_pix_format`, `struct device`, and `struct work_struct`.

## Control Flow
No runtime flow exists in the header. It defines the compile-time contract that lets `cedrus.c`, `cedrus_video.c`, `cedrus_dec.c`, and codec files call hardware helpers implemented in `cedrus_hw.c`.

## Dependencies
It relies on type definitions from `cedrus.h` and V4L2/device headers already included by implementation units.

## Integration Points
`cedrus.c` wires probe/remove and PM callbacks through these declarations. Codec files call `cedrus_engine_enable()`, while job dispatch calls `cedrus_dst_format_set()`.

## Risks
Because the header exposes low-level operations directly, callers must obey ordering: resources must be probed and runtime PM active before register writes, and codec-specific interrupts must be disabled before teardown.

## Test/Build Signals
Successful Cedrus module linkage validates declarations. Runtime validation is indirect through probe, streaming, interrupt completion, and watchdog behavior.
