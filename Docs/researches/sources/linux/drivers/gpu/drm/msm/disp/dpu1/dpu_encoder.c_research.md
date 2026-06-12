# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.c

## Purpose

This source implements the virtual DPU encoder that owns one logical display and delegates hardware-specific work to one or more physical encoders. It manages encoder creation, physical encoder setup, resource-control state, IRQ/vblank/frame-done callbacks, topology updates, DSC/CDM/CWB setup, kickoff sequencing, wait paths, timeout handling, writeback hooks, and debugfs state.

## Important APIs/Data Structures

- `struct dpu_encoder_virt` embeds `drm_encoder` and tracks physical encoders, current master/slave, pingpong/CWB/DSC blocks, masks, assigned CRTC/connector, locks, frame busy state, timeout timer, display info, idle-PC state, topology, wide bus, and DSC config.
- `enum dpu_enc_rc_events` and `enum dpu_enc_rc_states` define resource-control transitions.
- Public APIs include `dpu_encoder_init()`, `dpu_encoder_assign_crtc()`, `dpu_encoder_prepare_for_kickoff()`, `dpu_encoder_kickoff()`, `dpu_encoder_wait_for_commit_done()`, `dpu_encoder_wait_for_tx_complete()`, `dpu_encoder_update_topology()`, `dpu_encoder_needs_modeset()`, CWB/CDM helpers, CRC/MISR helpers, and vblank/frame-done callbacks.
- `dpu_encoder_helper_funcs` wires encoder atomic mode-set/enable/disable into DRM.

## Control Flow

Initialization allocates a virtual encoder, initializes locks/timers/work, copies `msm_display_info`, resolves INTF/WB blocks, and creates physical command, video, or writeback encoders. Atomic mode-set queries RM-assigned pingpong, CTL, DSC, CWB, and CDM resources and passes adjusted mode to physical encoders. Atomic enable enables slave then master, performs resource-control kickoff, configures vsync/dither, and marks enabled. CRTC kickoff calls prepare, which waits/resets as needed and preps DSC, then kickoff sets busy bits, triggers flush/start, and lets physical encoders do post-kickoff work. IRQ callbacks clear busy bits, schedule idle resource collapse, and notify CRTC frame events.

## Dependencies

The file depends on DRM encoder/atomic/writeback APIs, DPU KMS/RM, hardware CTL/INTF/CWB/DSPP/DSC/MERGE3D/CDM ops, physical encoder implementations, DPU core IRQ, DPU CRTC, display snapshot, DP/DSI helpers, MSM framebuffer format helpers, Linux timers, delayed work, mutexes, spinlocks, and debugfs.

## Integration Points

CRTC calls encoder prepare/kickoff/wait/vblank/topology functions. Physical encoders call helper APIs for IRQ waits, split config, CWB, CDM, cleanup, frame done, and vblank/underrun reporting. RM supplies hardware blocks during mode set. Catalog interface, pingpong, CWB, DSC, CDM, and perf data determine what topologies are possible. DP/DSI helpers provide wide-bus, DSC, YUV420, and peripheral-flush decisions.

## Risks

Resource-control state transitions are context-sensitive: frame-done can run in interrupt context while stop/kickoff use mutexes. Busy-mask handling must match physical encoder completion or frame-done timers will fire. CWB clone mode intentionally skips flush/start on the writeback encoder and relies on the real-time encoder, making ordering critical. DSC setup assumes valid paired pingpong/DSC resources. Timeout recovery triggers snapshots but still reports frame error to CRTC, so repeated failures affect bandwidth release and commit completion.

## Test/Build Signals

Signals include successful encoder allocation for DSI/DP/WB, atomic mode-set with RM resources, command/video display commits, split-display operation, vblank and underrun callbacks, frame-done callback and timer behavior, `wait_for_commit_done()` and `wait_for_tx_complete()` success, DSC and DSC-merge modes, CWB clone writeback, CDM YUV writeback/DP YUV420 paths, debugfs encoder status output, and display snapshot capture on underrun or timeout.
