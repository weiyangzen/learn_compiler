# Research: sources/linux/drivers/gpu/drm/msm/Kconfig

## Purpose
This Kconfig file defines the Qualcomm MSM/Snapdragon DRM driver and its selectable subfeatures. It controls the core MSM DRM module, GPU state capture, privileged GPU submit mode, XML validation for generated register headers, KMS support, framebuffer emulation, MDSS/MDP/DPU display backends, DisplayPort, DSI PHY variants, HDMI, and HDMI HDCP.

## Important APIs/Data Structures
- `config DRM_MSM` is the top-level tristate driver option with architecture/platform and subsystem dependencies.
- Debug/developer options include `DRM_MSM_GPU_STATE`, `DRM_MSM_GPU_SUDO`, and `DRM_MSM_VALIDATE_XML`.
- Display composition options include `DRM_MSM_KMS`, `DRM_MSM_MDSS`, `DRM_MSM_MDP4`, `DRM_MSM_MDP5`, and `DRM_MSM_DPU`.
- Output options include `DRM_MSM_DP`, `DRM_MSM_DSI`, DSI PHY generations, `DRM_MSM_HDMI`, and `DRM_MSM_HDMI_HDCP`.

## Control Flow
Kconfig flow is declarative. Enabling `DRM_MSM` pulls in GPU, memory-management, scheduler, firmware-loader, power-management, and sync dependencies. Selecting display blocks enables `DRM_MSM_KMS` and causes the Makefile to include the corresponding objects and generated headers.

## Dependencies
The top-level driver depends on DRM, common clock, IOMMU support, device tree, power management, and optional Qualcomm firmware/memory-management providers. Subfeatures select DRM bridge, panel, MIPI DSI, DisplayPort, HDMI, DSC, audio, and framebuffer helper dependencies as needed.

## Integration Points
`sources/linux/drivers/gpu/drm/msm/Makefile` consumes these symbols to build the appropriate `msm-y` and `msm-display-y` objects. `DRM_MSM_VALIDATE_XML` controls whether register XML generation validates against the rules-fd schema.

## Risks
- Many display features default to enabled once dependencies are met, increasing build surface.
- `DRM_MSM_GPU_SUDO` intentionally allows privileged userspace to submit kernel-level GPU commands and is unsafe for production.
- XML validation depends on Python `lxml`; missing tooling disables that option.
- Optional Qualcomm provider dependencies use `FOO || FOO=n` patterns that allow compile-test style builds but require runtime provider availability on real hardware.

## Test/Build Signals
Build signals include successful MSM builds under core-only and display-enabled configurations, generated-header creation with and without XML validation, and correct exclusion/inclusion of DP/DSI/HDMI/MDP/DPU objects based on config.
