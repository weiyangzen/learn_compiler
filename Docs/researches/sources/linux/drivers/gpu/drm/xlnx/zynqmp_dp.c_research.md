# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_dp.c

## Purpose
Implements the ZynqMP DisplayPort transmitter: register access, reset/PHY setup, AUX transfers, sink detection, link training, mode programming, DRM bridge callbacks, debugfs controls, vblank/HPD IRQ handling, and audio register hooks.

## Important APIs/Data Structures
Important internal structures include `struct zynqmp_dp`, `struct zynqmp_dp_link_config`, `struct zynqmp_dp_mode`, `struct zynqmp_dp_config`, and `struct zynqmp_dp_test`. Public APIs include probe/remove, vblank enable/disable, and audio channel/enable/N-M helpers.

## Control Flow
Probe allocates a DRM bridge, maps DP registers, acquires IRQ/reset/PHY resources, initializes hardware, requests IRQ, and stores `dpsub->dp`. Bridge attach registers AUX and enables interrupts. Atomic enable powers runtime PM, enables display, configures format/mode/transfer unit, wakes the sink, trains the link, and enables main stream. IRQ handling clears status, reports vblank, schedules HPD work, and completes AUX transactions.

## Dependencies
The file depends on DRM bridge/DP AUX helpers, DP DPCD helpers, PHY and reset frameworks, runtime PM, workqueues, debugfs, and display/subsystem APIs. It uses the DP register map defined locally in the file.

## Integration Points
`zynqmp_kms.c` attaches the DP bridge to the DRM encoder and receives vblank via `zynqmp_dpsub_drm_handle_vblank()`. `zynqmp_dpsub.c` owns probe/remove ordering. `zynqmp_dp_audio.c` calls the audio helpers to program DP audio registers.

## Risks
Link training is sensitive to sink DPCD data, lane/rate limits, AUX timeouts, and HPD timing. Debugfs knobs can override link settings and test patterns. Atomic enable has partial failure paths after runtime PM and display enable, so ordering matters.

## Test/Build Signals
Build requires DRM DP helpers, bridge support, PHY, reset, and runtime PM. Runtime signals include AUX success, HPD status, EDID reads, link training logs, vblank interrupts, and active DisplayPort output.
