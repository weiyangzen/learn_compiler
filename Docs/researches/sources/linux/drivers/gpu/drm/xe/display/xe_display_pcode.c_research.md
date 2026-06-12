# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_pcode.c

## Purpose
This file adapts Xe pcode mailbox helpers to the Intel display parent pcode interface.

## Important APIs/data structures
- `xe_display_pcode_read()` reads a pcode mailbox and returns two result dwords.
- `xe_display_pcode_write_timeout()` writes a pcode mailbox with a timeout.
- `xe_display_pcode_request()` issues a request with reply and timeout semantics.
- `xe_display_pcode_interface` publishes the callbacks to the display layer.

## Control flow
Each callback converts `struct drm_device` to `struct xe_device`, obtains the root tile, and delegates to `xe_pcode_read()`, `xe_pcode_write_timeout()`, or `xe_pcode_request()` on that tile.

## Dependencies
It depends on the Intel display parent interface, Xe device conversion helpers, and Xe pcode APIs.

## Integration points
Display power, bandwidth, and platform-management code can use the shared display pcode interface while Xe routes requests through its root tile pcode implementation.

## Risks
All requests are sent to the root tile. If future platforms require tile-specific pcode routing for display, this adapter would need expansion. Timeout values are caller-provided and must match pcode operation latency.

## Test/build signals
Build signals are linkage of `xe_display_pcode_interface`. Runtime signals include successful display pcode reads/writes during modeset, power, and bandwidth programming.
