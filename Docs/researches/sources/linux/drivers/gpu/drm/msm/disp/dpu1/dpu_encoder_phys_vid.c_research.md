# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_vid.c

## Purpose
`dpu_encoder_phys_vid.c` implements the video-mode physical encoder. It converts DRM display modes into INTF timing registers, configures programmable fetch, sets CTL topology and flush bits, handles vsync/underrun IRQs, and controls timing-engine enable/disable sequencing.

## Important APIs/Data Structures
Important functions include `drm_mode_to_intf_timing_params()`, `programmable_fetch_get_num_lines()`, `programmable_fetch_config()`, `dpu_encoder_phys_vid_setup_timing_engine()`, `dpu_encoder_phys_vid_enable()`, `dpu_encoder_phys_vid_disable()`, and the init function `dpu_encoder_phys_vid_init()`. It uses `struct dpu_hw_intf_timing_params`, `struct dpu_hw_intf_cfg`, DPU format descriptors, and the shared `dpu_encoder_phys` counters and ops table.

## Control Flow
Mode set stores VSYNC and underrun IRQ ids. Enable obtains the output format, configures split topology, sets up CDM for HDMI-style output if needed, programs timing, binds pingpong, sets 3D merge mode, and updates pending flush bits for INTF, merge-3D, CDM, and peripheral packets. Post-kickoff enables the timing engine once CTL flush has happened. Disable turns off timing, waits for vsync latching on the master, optionally waits again if status still reports enabled, then performs common cleanup.

## Dependencies
The file depends on DRM mode and DSC helpers, MSM format lookup, DPU CTL/INTF/pingpong/merge3d ops, `dpu_core_irq`, tracepoints, snapshot capture, and encoder helpers for DSC, CDM, widebus, split configuration, frame completion, and peripheral flush decisions.

## Integration Points
Video encoders use INTF timing-engine ops and CTL interface configuration. Vblank registration is exposed through `control_vblank_irq()`, and the IRQ handler decrements pending kickoff only after checking the CTL flush register. The implementation is sensitive to split-display topology, DP widebus timing adjustments, DSC compression timing, and YUV420 horizontal halving.

## Risks
Timing conversion rejects invalid modes only by logging and returning partially zeroed timing, so callers rely on earlier mode validation. Programmable fetch can only be placed in blanking; too-small porches warn about possible performance issues. Incorrect flush-mask reads can leave kickoff counters stuck. Disable sequencing depends on master-only vsync waits.

## Test/Build Signals
Build validates integration with DSC and hardware ops. Runtime signals include clean modeset enable, no vblank timeout while waiting for CTL flush clear, stable frame/line counts, no underrun spikes after timing changes, and correct operation for DP, DSI, split display, DSC, and YUV420 paths.
