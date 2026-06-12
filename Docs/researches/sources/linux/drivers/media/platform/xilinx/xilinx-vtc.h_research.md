# Research: sources/linux/drivers/media/platform/xilinx/xilinx-vtc.h

## Purpose
This header declares the public interface for the Xilinx Video Timing Controller driver, especially generator timing configuration used by other Xilinx video blocks.

## Important APIs/data structures
`struct xvtc_config` contains horizontal blank start, sync start/end, total size, vertical blank start, sync start/end, and total size. Public APIs are `xvtc_of_get()`, `xvtc_put()`, `xvtc_generator_start()`, and `xvtc_generator_stop()`. `XVTC_MAX_HSIZE` and `XVTC_MAX_VSIZE` define 8191-pixel/line hardware limits.

## Control flow
No standalone control flow exists. Consumers obtain a VTC device from a phandle, start the generator with a filled timing config, and stop it when streaming ends.

## Dependencies
It forward-declares `device_node` and `xvtc_device`; implementation details live in `xilinx-vtc.c`. Consumers must link against the VTC driver exports.

## Integration points
The TPG driver uses this header to start and stop timing generation based on stream dimensions and blanking controls. Device tree integration is through an `xlnx,vtc` phandle consumed by `xvtc_of_get()`.

## Risks
The config fields are raw timing values; the caller must ensure totals and sync windows are coherent and within maximum limits. `xvtc_put()` exists for symmetry but is currently a no-op in the implementation.

## Test/build signals
Build signals are successful inclusion by TPG or other Xilinx video drivers. Runtime signals include successful phandle resolution, VTC generator start returning zero, and valid timing output during streaming.
