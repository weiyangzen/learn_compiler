# Research: sources/linux/drivers/staging/media/atomisp/include/linux/atomisp.h

## Purpose
This header defines the public/private atomisp userspace ABI and shared camera ISP data structures. It covers hardware revision encodings, run modes, custom pixel/media-bus formats, ISP parameter blocks, statistics buffers, metadata, exposure, focus/extended-ISP controls, private IOCTL numbers, private V4L2 control IDs, buffer flags, and atomisp events.

## Important APIs and Data Structures
Key structures include `atomisp_nr_config`, `atomisp_tnr_config`, `atomisp_histogram`, `atomisp_ob_config`, `atomisp_ee_config`, `atomisp_3a_config`, grid and DVS structures, `atomisp_3a_statistics`, `atomisp_parm`, `atomisp_parameters`, table types for gamma/morphing/shading/MACC/CTC, `atomisp_overlay`, `atomisp_exposure`, and `atomisp_bc_video_package`. Important enums include optical-black mode, calibration type, metadata type, camera port, external ISP IDs, focus status, burst options, and custom color effects. The IOCTL macros define the atomisp private control surface.

## Control Flow
The header is declarative, but it shapes userspace/kernel control flow: userspace passes these structures through private V4L2 IOCTLs to get/set ISP processing parameters, retrieve statistics, provide per-frame settings, set exposure, manage digital stabilization, and subscribe to atomisp events. The `ATOMISP_BUFFER_HAS_PER_FRAME_SETTING` flag marks buffers carrying per-frame configuration, and `isp_config_id` tracks which configuration was applied to a frame.

## Dependencies
It depends on Linux integer types and V4L2 macro/type definitions supplied by includers. Many structures contain `__user` pointers, so callers and implementations must use proper userspace copy and validation rules.

## Integration Points
Sensor drivers use `struct atomisp_exposure` with `ATOMISP_IOC_S_EXPOSURE`, as the OV2722 driver in this work item does. Atomisp video nodes use the IOCTL constants, custom V4L2 controls, custom formats, and event IDs to expose ISP behavior beyond standard V4L2. Platform headers also reuse `enum atomisp_camera_port` for CSI port description.

## Risks
This is ABI-bearing: changing structure layout, enum values, IOCTL numbers, or control IDs can break userspace. Several IOCTLs intentionally reuse private numbers with different structures, so dispatcher context must be exact. Many parameter structures embed userspace pointers and nested pointers, making validation and compat handling high risk. Comments reserve some IOCTL numbers to avoid customer ABI conflicts, which constrains future additions.

## Test and Build Signals
Build signals include successful compilation of all atomisp userspace-facing code with stable struct definitions and IOCTL macros. Runtime validation should exercise get/set of ISP parameter groups, exposure IOCTL handling, statistics retrieval, event delivery for 3A/metadata/CSS reset, private V4L2 controls, and buffer flags for valid/invalid or per-frame settings.
