# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.h

## Purpose
`dpu_hw_catalog.h` defines the DPU hardware catalog schema. It describes feature bits, capability structures, per-block configuration records, performance and QoS tables, MDSS versioning, and the top-level `dpu_mdss_cfg` used by the driver to instantiate hardware abstractions.

## Important APIs/Data Structures
Important enums define SSPP, mixer, DSPP, CTL, WB, VBIF, DSC, QoS LUT, clock-control, and CDP features. Structures include sub-block descriptors (`dpu_scaler_blk`, `dpu_pp_blk`, `dpu_dsc_blk`), block configs (`dpu_mdp_cfg`, `dpu_ctl_cfg`, `dpu_sspp_cfg`, `dpu_lm_cfg`, `dpu_dspp_cfg`, `dpu_pingpong_cfg`, `dpu_dsc_cfg`, `dpu_intf_cfg`, `dpu_wb_cfg`, `dpu_cwb_cfg`, `dpu_cdm_cfg`), bus/perf configs, and top-level `dpu_mdss_cfg`.

## Control Flow
This header has no runtime control flow. It establishes a fixed data contract: SoC-specific catalog definitions populate the structs, and hardware init code consumes fields such as block ids, base offsets, lengths, feature bits, interrupt ids, supported formats, and performance tables.

## Dependencies
It depends on Linux kernel bitmap, bug, err, and kernel headers. Many fields reference DPU enum spaces from other included headers in compilation units, such as `enum dpu_intf`, `enum dpu_wb`, `enum dpu_cdm`, and DRM format extension types.

## Integration Points
The declarations at the bottom expose all supported platform catalogs, including MSM, SDM, SC, SM, SA, X1E, and newer named configurations. Hardware wrappers use catalog entries to set register bases and populate ops. Encoder paths use catalog version/capability data to choose TE, flush, writeback, CDM, CWB, and programmable-fetch behavior.

## Risks
The schema is widely shared, so adding fields or changing semantics affects every SoC catalog and hardware wrapper. Feature bits are interpreted by many independent modules; inconsistent use can advertise unsupported operations. Limits such as `MAX_BLOCKS`, `DPU_MAX_IMG_WIDTH`, and `DPU_MAX_IMG_HEIGHT` must remain aligned with hardware and users.

## Test/Build Signals
Build coverage includes every catalog initializer and hardware wrapper consuming these structs. Runtime signals include successful platform probe, correct resource allocation, mode validation against caps, and no register access to unsupported blocks or absent sub-block offsets.
