# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_dec.h

## Purpose
This header exposes the Cedrus mem2mem decode dispatcher entry point.

## Important APIs/Data Structures
- Declares `void cedrus_device_run(void *priv);`.

## Control Flow
No direct control flow. The declaration lets `cedrus.c` install `cedrus_device_run()` in `struct v4l2_m2m_ops`.

## Dependencies
It relies on callers and implementation agreeing that `priv` is a `struct cedrus_ctx *`, though the header intentionally keeps the prototype generic for V4L2 mem2mem.

## Integration Points
Included by `cedrus.c`, `cedrus_video.c`, and `cedrus_dec.c` for the mem2mem callback boundary.

## Risks
Changing the callback signature would break V4L2 mem2mem integration. The lack of type specificity means misuse is caught only at runtime if a wrong private pointer is passed.

## Test/Build Signals
A successful link verifies that the implementation in `cedrus_dec.c` satisfies the declaration and that `cedrus.c` can assign it to `.device_run`.
