# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.c

## Purpose

This source implements the DPU DRM CRTC object: atomic state handling, resource reservation, mixer/blend programming, color-processing setup, vblank and CRC handling, commit kickoff, frame completion, bandwidth coordination, enable/disable, mode validation, and debugfs reporting.

## Important APIs/Data Structures

- `dpu_crtc_funcs` wires DRM CRTC callbacks for reset, state duplicate/destroy, CRC, vblank, and debugfs registration.
- `dpu_crtc_helper_funcs` wires atomic enable/disable/check/begin/flush, mode validation, and scanout position.
- `dpu_crtc_init()` allocates and initializes `struct dpu_crtc`, frame-event work items, color management, self-refresh, and helper callbacks.
- `dpu_crtc_commit_kickoff()` coordinates encoder preparation, VBIF error clear, kickoff, frame-done timers, and frame-pending accounting.
- `dpu_crtc_frame_event_cb()` queues encoder frame events to CRTC worker context.
- `dpu_crtc_vblank_callback()` handles CRC collection and DRM vblank notification.
- `dpu_crtc_check_mode_changed()`, `dpu_crtc_vblank()`, `dpu_crtc_get_intf_mode()`, and `dpu_crtc_get_num_lm()` are external integration helpers.

## Control Flow

Atomic check reserves topology resources through RM when modes/connectors/color change, assigns plane resources when plane/zpos changes, marks planes needing dirtyfb for command/self-refresh, increments bandwidth references, and calls `dpu_core_perf_crtc_check()`. Atomic begin computes LM bounds, triggers encoder pending state, programs blending and color blocks. Atomic flush captures page-flip events, raises perf votes, and flushes planes. Commit kickoff validates encoders, prepares and kicks encoders, starts frame-done timers, and increments `frame_pending`. Encoder callbacks later queue frame events; the worker decrements `frame_pending`, releases bandwidth at zero, and completes waiters.

## Dependencies

The file depends on DRM atomic/vblank/color/self-refresh helpers, DPU KMS/RM, hardware LM/CTL/DSPP ops, DPU planes, encoders, VBIF, core perf, tracepoints, kthread work, completions, spinlocks, and catalog caps.

## Integration Points

CRTC is the central bridge between DRM atomic state and DPU hardware programming. It calls encoder APIs for topology, kickoff, vblank, frame-done, and interface mode. It calls plane APIs for flush and error marking. It uses RM for CTL/LM/DSPP/SSPP assignment and `dpu_core_perf` for bandwidth and clock votes. Catalog caps influence topology and mode validation.

## Risks

Commit ordering is sensitive: perf votes must update before kickoff, and bandwidth release must wait for frame completion. Frame-event pool exhaustion logs overflow and can leave commits waiting. Clone/CWB kickoff has special ordering that kicks writeback before real-time display. `dpu_crtc_get_intf_mode()` warns about lock context and returns the first encoder mode only. Resource allocation changes on color management can surprise callers because CTM/gamma may require DSPPs.

## Test/Build Signals

Signals include atomic modeset and page-flip success, no frame-done timeout on commits, proper vblank events, CRC collection for LM and encoder sources, command-mode dirtyfb behavior, self-refresh transitions, clone/writeback kickoff success, mode validation at mixer-width and clock limits, debugfs CRTC state output, and perf bandwidth release traces after frame completion.
