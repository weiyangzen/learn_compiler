# Research: sources/linux/drivers/media/platform/ti/omap/omap_voutlib.h

## Purpose
Declares the shared crop/window, buffer allocation, and DSS version helper interface for the OMAP video-output driver.

## Important APIs/data structures
- Declares V4L2 geometry helpers for default crop, new crop, try/new window, and new format setup.
- Declares `omap_vout_alloc_buffer()` and `omap_vout_free_buffer()` for page-backed contiguous allocation used by VRFB paths.
- Declares `omap_vout_dss_omap24xx()` and `omap_vout_dss_omap34xx()` for generation-specific scaling and rotation decisions.

## Control flow
- The header has no runtime logic. It allows `omap_vout.c` to call geometry and DSS-version helpers and allows `omap_vout_vrfb.c` to use the allocation helpers.

## Dependencies
Relies on callers including V4L2 type definitions and integer types before use. Implementations live in `omap_voutlib.c` and depend on OMAP DSS.

## Integration points
Sits between the main vout driver and shared helper implementation. It is also part of the dependency chain for the VRFB helper because VRFB shadow buffers use the allocation API.

## Risks
The allocation API exposes physical addresses as `u32`, so consumers should stay within legacy 32-bit OMAP addressing assumptions. The header does not include the V4L2 headers itself, so include ordering must supply the struct declarations.

## Test/build signals
Compilation of both `omap_vout.c` and `omap_vout_vrfb.c` validates prototype compatibility. Runtime validation is through the implementation users: crop/window ioctls and VRFB allocation.
