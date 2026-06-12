# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_ctrl.h

## Purpose
`dp_ctrl.h` declares the public MSM DisplayPort controller API. It exposes the small public controller object and lifecycle, power, link, stream, IRQ, PHY, PSR, and clock functions used by DP display orchestration.

## Important APIs/Data Structures
`struct msm_dp_ctrl` currently stores `wide_bus_en`, which affects stream pixel-rate programming. Public APIs include link/stream on/off functions, idle push, ISR, sink-request handler, constructor, reset, PHY init/exit, PSR config/set, core clock enable/disable, and IRQ enable/disable.

## Control Flow
The intended sequence is construction with `msm_dp_ctrl_get()`, core/PHY/AUX setup by display code, `msm_dp_ctrl_on_link()` for link training, `msm_dp_ctrl_on_stream()` for video, optional PSR and sink-request handling while active, ISR routing for controller/AUX completions, and one of the off functions during disable or powerdown.

## Dependencies
The header includes DP AUX, panel, and link declarations and forward-declares `struct phy`. It depends on DRM and Linux types through included headers and implementation users.

## Integration Points
DP display code owns a `struct msm_dp_ctrl *` and coordinates it with panel, AUX, link, audio, and bridge/connector state. The controller implementation uses panel/link/AUX objects passed at construction.

## Risks
The public struct is intentionally small; most state is private, so callers must use the API sequence rather than assuming internal state. `msm_dp_ctrl_irq_phy_exit()` is declared here but no implementation is present in the listed source file, so its definition must come from another file or represent dead/stale API in this subset.

## Test/Build Signals
Compile signals include successful linking of every declared function used by DP display code. Runtime signals include correct sequencing from link enable to stream enable and robust cleanup through the off variants.
