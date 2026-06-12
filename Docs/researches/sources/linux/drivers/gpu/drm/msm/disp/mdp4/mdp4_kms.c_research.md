# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.c

## Purpose
`mdp4_kms.c` is the platform and KMS root for MDP4. It probes resources, initializes hardware, creates planes/CRTCs/encoders/connectors, manages clocks/runtime PM, and registers the platform driver.

## Important APIs/Data Structures
Key functions include `mdp4_hw_init()`, `mdp4_enable()`, `mdp4_disable()`, `mdp4_modeset_init_intf()`, `modeset_init()`, `mdp4_kms_init()`, `mdp4_probe()`, and module registration helpers. It fills `struct mdp_kms_funcs` with MDP4-specific KMS hooks.

## Control Flow
Probe allocates `mdp4_kms`, maps MMIO, gets IRQ, regulator, and clocks, then calls `msm_drv_probe()` with `mdp4_kms_init()`. KMS init initializes the base MDP KMS, enables optional regulator, sets core/lut clocks, reads and validates MDP version, enables runtime PM, disables bootloader-left outputs, creates the GPU VM, builds modeset objects, allocates and pins a blank cursor BO, and sets mode limits. Modeset init creates VG overlay planes, RGB primary planes with two CRTCs, then initializes LVDS, DSI, and TMDS interfaces.

## Dependencies
It depends on DRM bridge/connector/vblank helpers, MSM GEM/MMU helpers, common clocks, regulators, platform devices, `mdp4_kms.h`, and encoder/CRTC/plane functions declared there.

## Integration Points
This file wires `mdp4_irq.c`, `mdp4_crtc.c`, `mdp4_plane.c`, and the three encoder implementations into the MSM DRM component framework. It attaches HDMI/DSI/bridge connectors through MSM and DRM bridge helpers.

## Risks
Some paths are fixed: two CRTCs, limited pipe assignments, DSI0 only, DMA_P for LCDC/DSI, DMA_E for DTV. Clock prepare/enable helpers do not unwind partial failures. `mdp4_modeset_init_intf()` contains a duplicated `possible_crtcs` assignment for LVDS. Failure cleanup relies on `mdp4_destroy()` handling partially initialized state.

## Test/Build Signals
Signals include successful platform probe for `qcom,mdp4`, valid version `v4.x`, modeset object creation, blank cursor IOVA pinning, and working LVDS/DSI/HDMI connector registration depending on hardware. Build must include all declared MDP4 submodules.
