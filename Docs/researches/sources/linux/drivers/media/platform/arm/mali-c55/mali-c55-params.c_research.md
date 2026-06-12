# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-params.c

## Purpose
`mali-c55-params.c` implements the Mali-C55 3A/configuration parameters video output node. It validates userspace ISP parameter buffers, queues them, consumes one buffer per frame, and writes supported parameter blocks into the ISP shadow configuration space.

## Important APIs/Data Structures
- `union mali_c55_params_block` provides typed views of a generic V4L2 ISP parameter block.
- `mali_c55_params_handlers[]` maps block types to register-writing functions for sensor offsets, auto-exposure histograms and weights, digital gain, AWB gains/config, and mesh shading.
- `mali_c55_params_block_types_info[]` provides validation sizes for each supported block type.
- `struct mali_c55_params_buf` owns a vb2 buffer plus a kernel scratch copy of the userspace config.
- Public functions are `mali_c55_params_write_config()`, `mali_c55_params_init_isp_config()`, `mali_c55_register_params()`, and `mali_c55_unregister_params()`.

## Control Flow
The metadata output node advertises `V4L2_META_FMT_MALI_C55_PARAMS`. Queue setup enforces one plane sized for the maximum params buffer. Buffer init allocates a scratch config, prepare validates the userspace buffer size, copies it into scratch memory, then validates block layout and sizes through V4L2 ISP helpers. Queued buffers are linked on a spinlock-protected list.

At ISP start and on every SOF interrupt, `mali_c55_params_write_config()` removes the first queued config, walks its block list, dispatches each block handler, and marks the buffer done. `mali_c55_params_init_isp_config()` applies baseline crop/input-size/Bayer/bypass settings and disables or defaults many ISP processing blocks before the first config is written to hardware.

## Dependencies
This file depends on Mali-C55 config UAPI definitions, V4L2 ISP parameter validation helpers, V4L2 metadata video-device/ioctl/fh/event helpers, videobuf2 DMA-contig, runtime PM, and register/context helpers.

## Integration Points
- The params video node links to the ISP params sink pad.
- Core and ISP startup call `mali_c55_params_init_isp_config()` and `mali_c55_params_write_config()`.
- Core ISR calls `mali_c55_params_write_config()` before swapping the next ping/pong config space.
- Pipeline readiness requires the params queue to be streaming.

## Risks
- The checked snapshot contains duplicated declarations/assignments, including duplicate `const struct mali_c55_params_awb_gains *gains;`, duplicate `.vidioc_try_fmt_meta_out`, and duplicate `mali_c55_ctx_update_bits(...)` text in `mali_c55_params_init_isp_config()`. These are likely compile blockers.
- `mali_c55_params_aexp_hist_weights()` computes the last `val` and `addr` but does not write the last register in the shown code, so the final zone weight may be dropped.
- `mali_c55_params_write_config()` assumes validation already guaranteed handler array bounds and non-null handlers; a validation gap would become a direct function-pointer call risk.
- Baseline config writes a large number of defaults; missing a new hardware block can leave stale config from boot defaults.
- Runtime PM and pipeline gating require userspace to stream this metadata output even for default/no-op parameters.

## Test/Build Signals
No build was run for this report. Compile should catch the duplicated syntax. Runtime signals should include metadata format reporting, params buffer validation failures for bad sizes/types, scratch copy lifetime through buf init/cleanup, per-block register writes, buffer completion sequence numbers, startup defaults, and frame-by-frame consumption under SOF interrupts.
