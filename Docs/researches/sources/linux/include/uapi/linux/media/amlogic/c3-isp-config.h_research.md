# Research: sources/linux/include/uapi/linux/media/amlogic/c3-isp-config.h

## Purpose
This header defines the Amlogic C3 ISP V4L2 userspace configuration ABI for statistics buffers and parameter blocks controlling auto white balance, auto exposure, autofocus, gamma, color correction, color space conversion, and black level correction.

## Important APIs/data structures
- Statistics structs describe AWB, AE, and AF zone statistics with max zone and point counts such as `C3_ISP_AE_MAX_ZONES`, `C3_ISP_AF_MAX_ZONES`, and `C3_ISP_AWB_MAX_ZONES`.
- `struct c3_isp_stats_info` groups statistics output metadata.
- `enum c3_isp_params_buffer_version` and `enum c3_isp_params_block_type` version and type parameter payloads.
- `c3_isp_params_block_header` aliases the generic `v4l2_isp_params_block_header`; block flags map to generic V4L2 ISP enable/disable flags.
- Parameter structs cover AWB gains/config, AE config, AF config, post-gamma tables, color correction matrix, color space conversion, black level correction, and the top-level parameter config.
- `C3_ISP_PARAMS_MAX_SIZE` computes maximum payload size and includes build-time layout checks.

## Control flow
Userspace receives statistics buffers from the ISP, computes 3A/control decisions, then submits a parameter configuration made of typed blocks. Each block header identifies the parameter type and enable/disable behavior, and the driver applies blocks to the corresponding ISP stage.

## Dependencies
The header depends on `linux/build_bug.h`, `linux/types.h`, and `linux/media/v4l2-isp.h` for generic ISP block headers and flags.

## Integration points
It integrates with V4L2 controls/buffers for the Amlogic C3 ISP driver, camera 3A algorithms, media controller pipelines, and generic V4L2 ISP parameter infrastructure.

## Risks
Statistics and parameter arrays have hardware-specific fixed maxima; userspace must not exceed them. Struct layout is ABI, and build-bug checks indicate layout/size constraints are intentional. Versioning must be honored before interpreting blocks. Fixed-point fields and tap-point enums require driver/userspace agreement.

## Test/build signals
Signals include UAPI compile checks, build-bug layout checks, V4L2 buffer size tests for stats and params, parameter block enable/disable tests, and camera pipeline tests that validate AE/AWB/AF statistics and applied controls.
