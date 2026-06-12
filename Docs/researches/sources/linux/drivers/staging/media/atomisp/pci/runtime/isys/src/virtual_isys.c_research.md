# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.c

## Purpose
This file implements virtual input-system stream lifecycle and configuration calculation for ISP2401. It maps high-level stream descriptors into stream2mmio, ibuf, DMA, CSI RX, PRBS, and metadata configuration structures while acquiring and releasing the backing resources.

## Important APIs/data structures
Public APIs are `ia_css_isys_stream_create()`, `ia_css_isys_stream_destroy()`, and `ia_css_isys_stream_calculate_cfg()`. Important structures include `isp2401_input_system_cfg_t`, `virtual_input_system_stream_t`, `virtual_input_system_stream_cfg_t`, `input_system_channel_t`, `input_system_input_port_t`, `isp2401_ib_buffer_t`, and the CSI/backend/DMA/ibuf config structures.

## Control flow
Stream creation clears the handle, stores metadata and stream IDs, creates an input port, creates the main channel, and optionally creates a metadata channel, rolling back prior resources on failure. Destroy releases input-port and channel resources. Config calculation fills channel config, optional metadata channel config, then input-port config and marks both stream and config valid.

## Dependencies
It depends on ISYS public APIs/resource managers, debug tracing, virtual command tokens, ISP constants, MIPI packet constants, and kernel math/string helpers.

## Integration points
`isys_init.c` initializes the resource managers this file consumes. `rx.c` prepares compressed and format fields used in stream descriptors. SP/input-system programming consumes the calculated virtual stream config.

## Risks
The source shows duplicated parameter names in `acquire_ib_buffer()` declaration/definition, making compile checks essential. Resource cleanup is manual and path-sensitive. Packet type classification, raw-packed stride math, metadata handling, and online/offline destination buffer selection are all correctness-sensitive.

## Test/build signals
Build should catch signature defects. Runtime tests should cover CSI and PRBS sources, metadata enabled/disabled, online/offline, raw-packed destination stride, resource exhaustion at each acquire step, and full create/calculate/destroy cycles that leave all managers balanced.
