# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.c

## Purpose
`dpu_hw_dsc.c` implements the legacy/basic DSC encoder hardware wrapper. It programs Display Stream Compression encoder registers, rate-control threshold tables, disable state, and optional DSC-to-pingpong mux binding.

## Important APIs/Data Structures
The exported API is `dpu_hw_dsc_init()`, which fills `struct dpu_hw_dsc_ops`. Important functions are `dpu_hw_dsc_disable()`, `dpu_hw_dsc_config()`, `dpu_hw_dsc_config_thresh()`, and `dpu_hw_dsc_bind_pingpong_blk()`. It consumes `struct drm_dsc_config` and topology flags `DSC_MODE_SPLIT_PANEL`, `DSC_MODE_MULTIPLEX`, and `DSC_MODE_VIDEO`.

## Control Flow
Configuration writes common mode, adjusts initial lines for command mode, computes slice last group size, and programs picture, slice, chunk, delay, scale, BPG offset, flatness, model size, and RC values. Threshold configuration writes buffer thresholds and per-range min QP, max QP, and BPG offsets. Bind programming computes a DSC CTL offset from DSC id and writes a pingpong mux value or disabled value.

## Dependencies
The file depends on DRM DSC helpers, DPU catalog and register I/O, DPU MDSS definitions, DRM managed allocation, and MDSS version data to decide whether pingpong binding is available.

## Integration Points
Encoder topology setup uses DSC wrappers when DSC compression is enabled, and CTL active/flush configuration references DSC bitmasks. INTF timing code uses DSC configuration indirectly through compression flags and bytes-per-line calculations.

## Risks
The register packing assumes DSC config values are already validated. Command mode adds one initial line, so mismatched topology flags can produce incorrect timing. Pingpong binding exists only for DPU 5+; older callers must handle absent ops. The CTL offset formula is hardware-specific.

## Test/Build Signals
Build validates DSC helper fields and op signatures. Runtime signals include successful DSC panel modes, correct compressed output, no DSC flush errors, and clean disable/re-enable behavior.
