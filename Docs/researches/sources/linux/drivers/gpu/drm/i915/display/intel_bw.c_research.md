# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bw.c

## Purpose
`intel_bw.c` owns display-memory bandwidth accounting for the i915 display engine. It reads platform memory/QGV/PSF characteristics, derives per-QGV bandwidth limits, tracks atomic display bandwidth demand, and decides how SAGV/QGV points must be restricted before and after plane updates. For newer platforms it also exports the QGV peak bandwidth value used by PM Demand.

## Important APIs and Data Structures
- `struct intel_bw_state` is the global atomic state for bandwidth: per-pipe data rate, per-pipe active plane count, active pipe mask, SAGV reject mask, legacy QGV mask, and MTL+ `qgv_point_peakbw`.
- `struct intel_qgv_point`, `struct intel_psf_gv_point`, and `struct intel_qgv_info` model memory frequency/timing points and PSF GV point data read from PCode, MCHBAR, or MMIO registers.
- `struct intel_sa_info` stores static system-agent parameters such as deburst, display RTIDs, programmable bandwidth limit, and derating.
- Public functions include `intel_bw_init_hw()`, `intel_bw_init()`, `intel_bw_atomic_check()`, `intel_bw_update_hw_state()`, `intel_bw_crtc_disable_noatomic()`, `icl_sagv_pre_plane_update()`, `icl_sagv_post_plane_update()`, `intel_bw_pmdemand_needs_update()`, `intel_bw_can_enable_sagv()`, and `intel_bw_qgv_point_peakbw()`.

## Control Flow
Initialization starts with `intel_bw_init()`, which creates a global atomic object and may force-disable SAGV on display versions 11-13. Hardware bandwidth tables are populated by `intel_bw_init_hw()`, which selects a platform path: ICL/TGL-style derived bandwidth, DG2 constant bandwidth, Xe2_HPD simplified bandwidth, or Xe3/Meteor Lake variants. QGV data is read by `intel_read_qgv_point_info()`, dispatching to MTL MMIO, DG1 MCHBAR, or ICL PCode readers.

During atomic check, `intel_bw_atomic_check()` updates active pipes, SAGV rejection masks, data rates, and active-plane counts. If the aggregate demand changed, `intel_bw_check_qgv_points()` converts bytes/s demand to MB/s and chooses either `icl_find_qgv_points()` for a mask of allowed QGV/PSF states or `mtl_find_qgv_points()` for a peak-bandwidth PM Demand parameter. Commit sequencing is split: `icl_sagv_pre_plane_update()` first applies additional QGV restrictions, then `icl_sagv_post_plane_update()` relaxes restrictions after plane programming.

## Dependencies
This file depends on i915 display atomic/global state, CRTC state helpers, DRAM discovery, PCode mailbox access, MCHBAR/uncore reads, display version/platform predicates, watermark helpers for per-CRTC bandwidth demand, and DRM logging/warning helpers. It includes register definitions from `intel_mchbar_regs.h`, `intel_display_regs.h`, and PCode constants from `<drm/intel/intel_pcode_regs.h>`.

## Integration Points
The bandwidth global object participates in the display atomic check/commit path. Watermark and plane calculations feed `intel_crtc_bw_data_rate()` and `intel_crtc_bw_num_active_planes()` into this state. PCode/QGV restrictions integrate with SAGV sequencing for display versions 11-13, while MTL+ integrates through PM Demand via `intel_bw_qgv_point_peakbw()` and `intel_bw_pmdemand_needs_update()`. Noatomic disable and HW-state update paths keep the global state coherent when CRTC state changes outside the regular atomic transaction.

## Risks
Bandwidth formulas are highly platform-specific and depend on accurate DRAM type, channel count, timing, deinterleave, and display-version branching. Wrong QGV masks can either reject valid modes or allow memory states that cannot sustain the display. QGV/PSF mask inversion is subtle because the stored value is the mask passed to PCode, not the set of allowed points. Serialization is required when masks or SAGV enablement change; missing it could race nonblocking commits. Several code comments mark incomplete or simplified logic, especially assumed burst length and Xe2_HPD/Xe3 ECC behavior.

## Test and Build Signals
Build coverage should catch mismatches in global object APIs, register constants, and platform feature macros. Runtime signals include DRM debug lines for QGV/PSF points, bandwidth groups, selected masks, and QGV peak bandwidth, plus errors from PCode request failures. Useful validation paths are multi-plane atomic commits, SAGV enable/disable transitions, display version 11-13 QGV restriction commits, MTL+ PM Demand updates, DG2 constant-bandwidth behavior, and suspend/resume or noatomic CRTC disable state restoration.
