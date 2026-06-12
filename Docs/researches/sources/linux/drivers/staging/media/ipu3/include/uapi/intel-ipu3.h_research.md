# Research: sources/linux/drivers/staging/media/ipu3/include/uapi/intel-ipu3.h

## Purpose

`intel-ipu3.h` defines the userspace ABI for Intel IPU3 camera processing metadata. It exposes the V4L2 metadata formats for IPU3 parameter input and 3A statistics output, the Intel-specific V4L2 control base, and the packed binary layouts that userspace camera stacks must fill or consume. The file is a contract header: it contains no executable logic, but its struct sizes, bitfields, alignments, and array dimensions directly determine the metadata buffers exchanged through V4L2 meta queues.

The header covers two broad ABI surfaces. `V4L2_META_FMT_IPU3_STAT_3A` describes statistics output from AWB, AE, AF, and AWB filter-response blocks. `V4L2_META_FMT_IPU3_PARAMS` describes parameter input for the accelerator cluster, ISP VMEM/DMEM parameter regions, optical black grid data, and per-block update flags.

## Important APIs/Data Structures

The public identifiers are the V4L2 metadata fourccs `V4L2_META_FMT_IPU3_PARAMS` and `V4L2_META_FMT_IPU3_STAT_3A`, plus the Intel IPU3 control IDs `V4L2_CID_INTEL_IPU3_BASE` and `V4L2_CID_INTEL_IPU3_MODE`. All substantive interfaces are packed structs intended to be copied as binary data.

Important 3A structures include `ipu3_uapi_grid_config`, `ipu3_uapi_awb_raw_buffer`, `ipu3_uapi_awb_config_s`, `ipu3_uapi_ae_raw_buffer_aligned`, `ipu3_uapi_ae_grid_config`, `ipu3_uapi_ae_config`, `ipu3_uapi_af_filter_config`, `ipu3_uapi_af_raw_buffer`, `ipu3_uapi_awb_fr_raw_buffer`, `ipu3_uapi_4a_config`, `ipu3_uapi_stats_3a_bubble_info_per_stripe`, `ipu3_uapi_ff_status`, and the aggregate `ipu3_uapi_stats_3a`. These define grid dimensions, statistics tables, fixed-function enable status, and per-stripe bubble/debug metadata.

Important parameter structures include the accelerator aggregate `ipu3_uapi_acc_param`, image-processing block configs for BNR, demosaic, CCM, gamma, CSC, CDS, shading, IEFD, YDS, CHNR, Y edge enhancement/noise reduction, TCC, ANR, AWB/AE/AF, and the ISP-specific `ipu3_uapi_isp_lin_vmem_params`, `ipu3_uapi_isp_tnr3_vmem_params`, `ipu3_uapi_isp_tnr3_params`, `ipu3_uapi_isp_xnr3_vmem_params`, `ipu3_uapi_isp_xnr3_params`, and `ipu3_uapi_obgrid_param`. The aggregate `ipu3_uapi_params` is the top-level parameter buffer.

`ipu3_uapi_flags` is the main selective-update mechanism. It contains bitfields for GDC, obgrid, each accelerator parameter block, VMEM/DMEM noise-reduction parameters, and optical-black grid parameters. Userspace can submit a large `ipu3_uapi_params` buffer while marking only the fields that should be applied.

## Control Flow

There is no runtime control flow in this header. The implicit data flow is V4L2 metadata exchange: userspace writes `ipu3_uapi_params` to a metadata output queue using `V4L2_META_FMT_IPU3_PARAMS`, and the driver/firmware produces `ipu3_uapi_stats_3a` using `V4L2_META_FMT_IPU3_STAT_3A`.

Within the layouts, control is expressed through enable and update bitfields. Examples include `ipu3_uapi_ff_status` for fixed-function 3A enable state, `ipu3_uapi_ae_grid_config.ae_en` and reset bits for AE histogram behavior, AWB threshold flags such as `IPU3_UAPI_AWB_RGBS_THR_B_EN`, and the field-level update mask in `ipu3_uapi_flags`.

## Dependencies

The file includes only `<linux/types.h>` and relies on UAPI integer types such as `__u8`, `__u16`, `__u32`, and `__s16`. It also relies on V4L2 definitions available to users of the header, including `v4l2_fourcc` and `V4L2_CID_USER_BASE`, although those are not included directly here.

The ABI uses GCC attributes such as `__packed`, `__attribute__((packed))`, `__attribute__((aligned(32)))`, and bitfields. These layout choices are part of the interface and must match kernel, firmware, and userspace assumptions.

## Integration Points

The primary integration point is the V4L2 metadata queue API. Camera HALs, libcamera pipeline handlers, or other userspace IPU3 controllers use the metadata fourccs and these packed structs to submit tuning parameters and retrieve statistics.

Kernel-side IPU3 code consumes these structures directly or embeds compatible variants. `ipu3-abi.h` includes this header and reuses many UAPI structures in firmware ABI aggregates such as `imgu_abi_acc_param`, while adding firmware-only wrapping, stripe, BDS, DVS, OSYS, and SP/ISP data structures.

The array-size macros are also shared integration constants. `IPU3_UAPI_MAX_STRIPES`, `IPU3_UAPI_ISP_VEC_ELEMS`, AWB/AF/AWB-FR maximum table sizes, and shading/ANR/TCC LUT sizes constrain both buffer allocation and firmware parameter packing.

## Risks

The largest risk is ABI drift. Any change to field order, bitfield width, packing, alignment, array size, or enum-like constant can break existing userspace or firmware expectations. Because many structures are deeply nested, even a small padding change can shift later fields in `ipu3_uapi_params` or `ipu3_uapi_stats_3a`.

Bitfields are a portability risk across compilers and endianness assumptions, but this is a Linux UAPI header tied to the kernel's supported ABI conventions. Consumers should not reinterpret these structures with different packing rules.

Buffer-size macros are derived from maximum grid, stripe, and bubble dimensions. Off-by-one errors in userspace allocation or stale copies of these definitions can corrupt metadata parsing. Some comments also indicate hardware limitations, such as current IPU3 not outputting AE statistics into `ae_raw_buffer`, so userspace must handle documented gaps instead of assuming every declared field is populated.

The file is staging-driver UAPI, but it is still userspace visible. Cleanup or renaming is risky unless coordinated with every consumer of the metadata formats.

## Test/Build Signals

Build signals are mostly compile-time: this header must parse as a UAPI C header, all struct definitions must be visible to both kernel and userspace builds, and constants must remain compatible with code in `ipu3-abi.h` and other IPU3 driver files.

Runtime signals come from successful V4L2 metadata negotiation with `V4L2_META_FMT_IPU3_PARAMS` and `V4L2_META_FMT_IPU3_STAT_3A`, correct metadata buffer sizes for `ipu3_uapi_params` and `ipu3_uapi_stats_3a`, and stable camera operation with valid 3A statistics and parameter updates. Practical regression checks should include compiling the IPU3 staging driver and any userspace consumer that includes this header.
