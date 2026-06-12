# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vdsc.c

## Purpose

`intel_vdsc.c` implements Display Stream Compression (DSC/VDSC) setup for i915 display pipelines. It computes DSC picture parameter set values, chooses slice topology, programs PPS/rate-control registers, enables/disables DSC and joiner control bits, writes link-level PPS payloads for DP/DSI, reads hardware state back, and contributes CDCLK/prefill constraints.

## Important APIs/Data Structures

- Public entry points include `intel_dsc_source_support()`, `intel_dsc_get_slice_config()`, `intel_dsc_compute_params()`, `intel_dsc_enable()`, `intel_dsc_disable()`, `intel_dsc_get_config()`, `intel_dsc_dp_pps_write()`, `intel_dsc_dsi_pps_write()`, `intel_vdsc_min_cdclk()`, and `intel_vdsc_prefill_lines()`.
- `struct drm_dsc_config` is the core DSC parameter object stored in `crtc_state->dsc.config`.
- `struct intel_dsc_slice_config` describes pipes per line, streams per pipe, and slices per stream.
- PPS register definitions and joiner bits come from `intel_vdsc_regs.h`.
- RC quantization tables are accessed through `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()`.

## Control Flow

Capability starts in `intel_dsc_source_support()`, which rejects unsupported display versions/transcoders. Atomic computation uses `intel_dsc_get_slice_config()` to validate slice topology, then `intel_dsc_compute_params()` fills picture size, slice size, color conversion flags, BPP/BPC, RC buffer thresholds, RC range parameters, mux word size, and initial scale. Newer display versions derive RC values through local interpolation unless DSI DSC 1.1 needs table-backed values.

Commit programming calls `intel_dsc_enable()`. It first writes PPS values and RC tables to the correct pipe or transcoder DSC instances, then sets DSS control bits for VDSC engines, small joiner, bigjoiner, or ultrajoiner. Link transport helpers separately pack and send the same PPS to DSI devices or DP infoframes. Readout reverses this path by checking DSC power, reading DSS control, determining stream count, and unpacking PPS registers into `crtc_state`.

## Dependencies

The file depends on DRM DSC helpers, fixed-point helpers, i915 MMIO access, display power domains, CRTC/joiner helpers, DP/DSI encoder helpers, VDSC register definitions, and Intel QP tables. It assumes `crtc_state` already contains mode timing, output format, pipe BPP, compressed BPP, transcoder, joiner topology, and slice config.

## Integration Points

Modeset computation uses this file to validate DSC modes and calculate CDCLK limits. Encoder code calls DP/DSI PPS writers. Power code uses `intel_dsc_power_domain()` to keep the required VDSC power well active. State dump/debug paths call `intel_vdsc_state_dump()`. Prefill and watermark logic consume `intel_vdsc_prefill_lines()` and `intel_vdsc_min_cdclk()`.

## Risks

Register selection differs between pipe DSC, eDP/DSI transcoder DSC, and BMG third-engine support; incorrect routing can program the wrong PPS block. Slice dimension rules differ for RGB/YUV444 and YUV420, and native 420 doubles the programmed DSC BPP. Readout currently does not recover all slice topology fields. Joiner and DSC enable sequencing is sensitive because DSS bits combine compression, small joiner, bigjoiner, and ultrajoiner behavior. CDCLK math must include DSC slice bubbles or bandwidth checks can be optimistic.

## Test/Build Signals

Build signals include successful compilation with DRM DSC helpers and register macros. Runtime signals include DRM KMS debug messages for invalid slice dimensions/BPC, warnings when PPS instances disagree, successful modesets with DP DSC, DSI DSC 1.1 panels, YUV420 DSC on display version 14+, bigjoiner/ultrajoiner modes, and state readout matching programmed PPS. Bandwidth tests should exercise CDCLK selection and DSC bubble-adjusted pixel rates.
