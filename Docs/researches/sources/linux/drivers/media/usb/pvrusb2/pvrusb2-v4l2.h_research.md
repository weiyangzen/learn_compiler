# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-v4l2.h

## Purpose
This header declares the pvrusb2 V4L2 adapter interface used by the broader pvrusb2 context layer.

## Important APIs/data structures
It forward-declares `struct pvr2_v4l2` and declares `pvr2_v4l2_create(struct pvr2_context *)`. The header also includes `pvrusb2-context.h` so callers can pass the context type.

## Control flow
There is no executable control flow. The intended flow is that context setup code includes this header, calls `pvr2_v4l2_create()`, and then the implementation handles V4L2 node creation and lifetime.

## Dependencies
The only direct dependency is `pvrusb2-context.h`. The implementation behind the declaration depends on V4L2, pvrusb2 hardware, channel, and ioread layers.

## Integration points
This is the narrow public boundary between pvrusb2 core context management and the V4L2-facing implementation in `pvrusb2-v4l2.c`.

## Risks
Because the concrete `struct pvr2_v4l2` is opaque, all callers must rely on the create function and implementation-owned lifetime rules. Header drift would be visible as link failures rather than compile-time structure access failures.

## Test/build signals
Successful compile and link of pvrusb2 context code against `pvr2_v4l2_create()` is the main signal. Runtime validation belongs to the V4L2 node registration path in the C file.
