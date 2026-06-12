# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_crtc.c

## Purpose
`mdp4_crtc.c` implements MDP4 CRTC objects, including overlay mixer programming, commit flushes, vblank-driven page flip completion, hardware cursor handling, and CRTC-to-interface routing.

## Important APIs/Data Structures
`struct mdp4_crtc` embeds `drm_crtc` and tracks overlay ID, DMA path, mixer index, enable state, pending vblank event, flushed mask, cursor state, flip work, and IRQ handlers. Public functions include `mdp4_crtc_vblank()`, `mdp4_crtc_set_config()`, `mdp4_crtc_set_intf()`, `mdp4_crtc_wait_for_commit_done()`, and `mdp4_crtc_init()`.

## Control Flow
Atomic enable powers MDP4, restores vblank handling, registers error IRQs, flushes current state, and marks enabled. Atomic disable turns vblank off, unregisters error IRQs, disables clocks, and sends pending inactive events. Atomic flush stores the event, programs blend state, flushes planes/overlay, and registers a vblank IRQ for flip completion. The vblank IRQ sends page-flip events and updates queued cursor changes. Cursor set/move pins GEM buffers, updates cursor state under lock, and defers register programming to vblank.

## Dependencies
It depends on `mdp4_kms.h`, DRM atomic/vblank/flip-work helpers, and MSM GEM IOVA helpers. Register definitions come from `mdp4.xml.h` through the KMS header.

## Integration Points
`mdp4_kms.c` creates CRTCs with primary planes. MDP4 encoders call `mdp4_crtc_set_config()` and `mdp4_crtc_set_intf()` while enabling outputs. IRQ dispatch in `mdp4_irq.c` calls `mdp4_crtc_vblank()` to handle DRM vblank.

## Risks
Cursor register writes are constrained to vblank because direct updates can underflow. `setup_mixer()` notes possible locking gaps while considering all CRTCs. Flush completion waits only 50 ms. There is a duplicated local declaration in atomic disable, which is harmless only if the compiler accepts the exact source state.

## Test/Build Signals
Build signals include successful CRTC helper registration and no duplicate-declaration errors. Runtime signals include page-flip events at vblank, no underflow error IRQ churn, cursor movement without stale BO leaks, and `mdp4_crtc_wait_for_commit_done()` returning without timeout warnings.
