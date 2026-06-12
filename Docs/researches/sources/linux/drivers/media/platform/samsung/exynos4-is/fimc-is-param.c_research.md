# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-param.c

## Purpose
This file builds and synchronizes FIMC-IS firmware parameter blocks. It maintains per-scenario host-side configuration in `struct fimc_is::config[]`, copies pending blocks into the firmware shared parameter region, and provides setters for sensor frame rate, frame size, ISP controls, DRC, and face-detection options.

## Important APIs/data structures
Important functions include `__fimc_is_hw_update_param()`, `__get_pending_param_count()`, `__is_hw_update_params()`, `__is_set_frame_size()`, `fimc_is_hw_get_sensor_max_framerate()`, `__is_set_sensor()`, the `__is_set_isp_*()` setters, `__is_set_drc_control()`, the `__is_set_fd_*()` setters, and `fimc_is_set_initial_params()`. Main data structures are `struct chain_config`, `struct is_region`, `struct is_param_region`, and the parameter structs from `fimc-is-param.h`.

## Control flow
Setters mutate the current scenario's cached parameter block and set a bit in `p_region_index`. `__is_hw_update_params()` walks the pending bitmaps, copies changed blocks into `is->is_p_region->parameter`, and leaves mailbox submission to `fimc_is_itf_s_param()` in `fimc-is-regs.c`. Initial parameter setup populates global, ISP, sensor, DRC, and FD defaults for a scenario, marking each block that must be sent to firmware.

## Dependencies
The file depends on FIMC-IS core state, command/scenario constants, parameter definitions, firmware error constants, register interface helpers, sensor IDs, Linux bit operations, and V4L2 media-bus frame formats.

## Integration points
`fimc-is.c` calls `fimc_is_set_initial_params()` during hardware initialization for all four scenarios and then submits them through `fimc_is_itf_s_param()`. ISP subdev/control code in sibling files can use the setters to alter firmware parameters.

## Risks
Parameter blocks are copied as fixed 64-byte chunks, so structure layout must match firmware exactly. Bitmap handling spans two `unsigned long` words; high-numbered parameters rely on consistent bit indexing. Some declarations in the header are not implemented in this file, suggesting either sibling implementations or stale prototypes. Incorrect pending bits can leave firmware with stale configuration.

## Test/build signals
Build signals include no struct-size or prototype conflicts against `fimc-is-param.h`. Runtime signals include successful initial parameter submission, firmware clearing `IS_ST_BLOCK_CMD_CLEARED`, correct frame-size propagation, and no `IS_ERROR_SET_PARAMETER` replies during initialization or control changes.
