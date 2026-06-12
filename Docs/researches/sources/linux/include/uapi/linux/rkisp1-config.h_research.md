# Research: sources/linux/include/uapi/linux/rkisp1-config.h

## Purpose
`rkisp1-config.h` defines the userspace ABI for configuring and reading statistics from the Rockchip RKISP1 image signal processor through V4L2 media pipelines. It describes both the legacy parameter/statistics buffers and the newer extensible parameter block format used by camera tuning software and ISP drivers.

## Important APIs/Data Structures
The header exports module bitmasks such as `RKISP1_CIF_ISP_MODULE_BLS`, `RKISP1_CIF_ISP_MODULE_AWB`, `RKISP1_CIF_ISP_MODULE_DPF`, and statistics flags such as `RKISP1_CIF_ISP_STAT_AWB` and `RKISP1_CIF_ISP_STAT_HIST`. Configuration structures cover ISP blocks including black level subtraction, defective pixel correction, sensor degamma, lens shading correction, image effects, color processing, AWB gains and measurement, filters, demosaic, color correction, gamma output, histogram, auto-exposure, autofocus, denoise prefilter, companding, and WDR. `struct rkisp1_params_cfg` is the legacy combined configuration container, while `struct rkisp1_stat_buffer` carries measured AWB, AE, AF, histogram, and versioned statistics. `enum rkisp1_ext_params_block_type`, the `rkisp1_ext_params_block_header` alias, per-block `rkisp1_ext_params_*` wrappers, `RKISP1_EXT_PARAMS_MAX_SIZE`, and `struct rkisp1_ext_params_cfg` define the extensible buffer ABI.

## Control Flow
There is no executable control flow in the header. Userspace populates module masks and configuration structures, queues them to the V4L2 RKISP1 parameters node, and the kernel applies enabled ISP blocks at frame boundaries. Statistics flow in the opposite direction: the ISP driver fills `rkisp1_stat_buffer` records for userspace 3A algorithms, which then compute the next parameter set. For extensible parameters, userspace builds a buffer as a sequence of typed block headers and payloads; the driver walks those blocks and applies only supported/enabled block types.

## Dependencies
The header depends on fixed-width Linux types, `linux/build_bug.h`, and `linux/media/v4l2-isp.h`. It reuses V4L2 ISP block header and block flag definitions and is tightly coupled to RKISP1 hardware register limits encoded as max-size and range macros.

## Integration Points
Primary integration is with the RKISP1 V4L2 media driver, libcamera or other camera tuning stacks, and userspace 3A control loops. The `RKISP1_CID_SUPPORTED_PARAMS_BLOCKS` control advertises supported extensible blocks so applications can adapt to hardware and driver capability.

## Risks
This is a large ABI surface with many fixed array sizes and hardware-specific value ranges. Version differences between RKISP1 v10, v12, and later extensible blocks can cause mis-sized buffers, truncated statistics, or rejected controls if userspace assumes one layout. Reserved fields, padding, signed coefficient ranges, and block enable/disable flags must remain stable because they cross the kernel/userspace boundary.

## Test/Build Signals
Useful signals include UAPI header compilation, V4L2 compliance on the params and stats nodes, static checks for expected structure sizes, successful parsing of extensible parameter blocks up to `RKISP1_EXT_PARAMS_MAX_SIZE`, and camera pipeline tests that verify AWB/AE/AF/statistics exchange across frame updates.

