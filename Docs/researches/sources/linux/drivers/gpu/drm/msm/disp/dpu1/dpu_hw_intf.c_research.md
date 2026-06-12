# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.c

## Purpose
`dpu_hw_intf.c` implements the DPU interface timing-engine wrapper. It programs video timing, data timing, panel format, programmable fetch, timing enable, pingpong muxing, MISR, DSI tearcheck, external TE, autorefresh disable, vsync source selection, and command-mode datapath flags.

## Important APIs/Data Structures
The exported API is `dpu_hw_intf_init()`. Important routines include `dpu_hw_intf_setup_timing_engine()`, `dpu_hw_intf_setup_prg_fetch()`, `dpu_hw_intf_bind_pingpong_blk()`, `dpu_hw_intf_get_status()`, `dpu_hw_intf_enable_te()`, `dpu_hw_intf_connect_external_te()`, `dpu_hw_intf_disable_autorefresh()`, `dpu_hw_intf_vsync_sel_v8()`, and `dpu_hw_intf_program_intf_cmd_cfg()`.

## Control Flow
Timing setup computes horizontal/vertical periods, display and active windows, polarity, data-valid windows, panel format bits, and generation-specific INTF_CONFIG2 fields, with DP-specific timing adjustments and DSC/widebus data-width handling. Programmable fetch toggles bit 31 in INTF_CONFIG and writes fetch start. TE setup writes tearcheck counters and thresholds, while autorefresh disable disconnects TE, clears autorefresh, polls line count until safe, and reconnects TE. Initialization installs ops based on interface type and MDSS version.

## Dependencies
The file depends on DPU register I/O, catalog INTF entries, DPU tracepoints, MSM format descriptors/macros, DPU tearcheck/vsync structures, Linux polling/delay helpers, and DRM managed allocation.

## Integration Points
Video encoders program timing and enable/disable timing through this wrapper. Command encoders use INTF TE, external TE, autorefresh disable, and command config on DPU 5+/7+. CTL and CDM topology use the INTF id, and IRQ catalog fields point to INTF vsync/underrun/TE events.

## Risks
Timing register calculations are sensitive to mode validation, DP/DSI differences, DSC compression, YUV/RGB panel format, and widebus. Autorefresh disable uses a polling timeout tied to kickoff timeout. TE ops are installed only for DSI on DPU 5+, so command-mode callers must check support. DPU 8 vsync source selection rejects unsupported watchdog timers.

## Test/Build Signals
Build validates register definitions and op signatures. Runtime signals include stable video timing, correct line/frame counts, working command-mode TE, no autorefresh disable failures, valid MISR collection, and no underflow after widebus/DSC timing changes.
