# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.h

## Purpose

This header declares the public interface for DPU virtual encoders and defines display metadata shared with KMS/CRTC setup. It exposes frame-event flags, display tiling information, kickoff/wait/vblank APIs, topology helpers, CRC helpers, DSC/writeback helpers, and encoder initialization.

## Important APIs/Data Structures

- Frame event flags: `DPU_ENCODER_FRAME_EVENT_DONE`, `ERROR`, `PANEL_DEAD`, and `IDLE`.
- `IDLE_TIMEOUT` defines the default idle power-collapse delay.
- `MAX_H_TILES_PER_DISPLAY` bounds split display tiling.
- `struct msm_display_info` describes interface type, horizontal tile count, controller instances, command-mode status, and TE/vsync source.
- Public functions include `dpu_encoder_init()`, `dpu_encoder_assign_crtc()`, `dpu_encoder_prepare_for_kickoff()`, `dpu_encoder_kickoff()`, `dpu_encoder_wait_for_commit_done()`, `dpu_encoder_wait_for_tx_complete()`, `dpu_encoder_get_intf_mode()`, CRC/MISR helpers, topology/modeset helpers, writeback job hooks, CWB/DSC queries, and frame-done timer control.

## Control Flow

The header has no executable control flow. Its declarations define the CRTC-to-encoder lifecycle: assign CRTC on enable, update topology during atomic check, prepare/kickoff during commit, wait for commit/transfer completion as needed, report frame events back to CRTC, and clean up writeback jobs.

## Dependencies

It includes DRM CRTC declarations and `dpu_hw_mdss.h` for DPU interface and vsync enums. Several prototypes depend on DRM atomic state, display modes, writeback jobs, and `struct msm_display_topology` from surrounding declarations.

## Integration Points

`dpu_crtc.c` uses most of this header to drive encoder kickoff, vblank toggling, topology selection, interface-mode queries, writeback job handling, and frame-done timers. KMS uses `dpu_encoder_init()` while building encoders from display information. Physical encoder code uses complementary helpers implemented in `dpu_encoder.c`, although not all are declared here.

## Risks

The header is a cross-module contract; changing frame-event bits, tile limits, or `msm_display_info` fields can affect KMS, CRTC, DP/DSI, and writeback code. `IDLE_TIMEOUT` uses an arithmetic expression in milliseconds-like units, so downstream code must preserve its intended timing. Functions that accept raw `struct drm_encoder *` assume the encoder is a DPU virtual encoder.

## Test/Build Signals

Build signals include successful compilation of CRTC, KMS, writeback, and physical encoder users. Runtime signals include CRTC assignment and vblank toggling, successful kickoff/wait paths, topology updates for DSC/CDM/CWB, valid CRC value counts and reads, writeback job preparation/cleanup, and correct frame event propagation to CRTC.
