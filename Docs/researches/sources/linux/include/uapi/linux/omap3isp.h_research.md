# Research: sources/linux/include/uapi/linux/omap3isp.h

## Purpose
This header defines the private V4L2 userspace ABI for the TI OMAP3 Image Signal Processor. It covers ISP module configuration for CCDC, preview, AE/AWB, histogram, autofocus, statistics retrieval, and V4L2 events.

## Important APIs/Data Structures
Private ioctls include `VIDIOC_OMAP3ISP_CCDC_CFG`, `VIDIOC_OMAP3ISP_PRV_CFG`, `VIDIOC_OMAP3ISP_AEWB_CFG`, `VIDIOC_OMAP3ISP_HIST_CFG`, `VIDIOC_OMAP3ISP_AF_CFG`, `VIDIOC_OMAP3ISP_STAT_REQ`, and `VIDIOC_OMAP3ISP_STAT_EN`. Event IDs report AEWB, AF, and histogram readiness. Major structs include `omap3isp_h3a_aewb_config`, `omap3isp_hist_config`, `omap3isp_h3a_af_config`, `omap3isp_stat_data`, `omap3isp_ccdc_update_config`, and `omap3isp_prev_update_config`, plus many sub-configuration structs for filters, tables, gains, culling, black clamp, lens shading, color conversion, and gamma.

## Control Flow
Userspace configures module blocks through private V4L2 ioctls, using update masks and enable flags to identify which hardware subfeatures should change. Statistics modules produce events; userspace then requests statistics data with `VIDIOC_OMAP3ISP_STAT_REQ` into a provided buffer. CCDC and preview configuration often passes pointers to detailed sub-structures or large tables in userspace memory.

## Dependencies
The header includes `<linux/types.h>` and `<linux/videodev2.h>`. It uses V4L2 private ioctl numbering, V4L2 event constants, `struct timeval` for userspace, `__user` pointer annotations, and a kernel-only time32 compatibility struct.

## Integration Points
The ABI integrates with V4L2 device nodes for OMAP3 ISP pipelines. Camera applications, calibration tools, or ISP control daemons can configure sensor processing and consume hardware statistics for 3A algorithms.

## Risks
This is a large pointer-rich ABI, so structure layout, 32-bit compatibility, and userspace pointer validation are high-risk. Many fields have documented min/max/even-value constraints that must be enforced by the driver and respected by callers. Common fields in statistics configs must remain first and in the same order as internal generic config expectations. Table sizes such as gamma, CFA, and lens shading can be large and must match buffer-size fields.

## Test/Build Signals
Build signals include successful compilation in both userspace and kernel contexts, especially around `struct timeval`, `__user`, and `VIDIOC_OMAP3ISP_STAT_REQ_TIME32`. Runtime tests should configure each module with valid and invalid bounds, subscribe to statistics events, request buffers of exact and insufficient size, and validate config counters and frame numbers.
