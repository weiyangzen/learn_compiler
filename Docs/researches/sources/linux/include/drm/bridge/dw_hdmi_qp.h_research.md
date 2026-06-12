# Research: sources/linux/include/drm/bridge/dw_hdmi_qp.h

## Purpose
This header defines the public platform interface for the newer DesignWare HDMI QP bridge variant. It is a compact bind/suspend/resume and PHY-callback contract used by SoC glue drivers.

## Important APIs/data structures
- `struct dw_hdmi_qp_phy_ops` supplies PHY `init`, `disable`, `read_hpd`, and `setup_hpd` callbacks.
- `struct dw_hdmi_qp_plat_data` carries PHY callbacks/data, main and CEC IRQ numbers, reference clock rate, supported output color formats, and maximum bits per component.
- `dw_hdmi_qp_bind()` creates/binds the bridge to a DRM encoder.
- `dw_hdmi_qp_suspend()` and `dw_hdmi_qp_resume()` expose power-management hooks.

## Control flow
A platform driver fills `dw_hdmi_qp_plat_data` and calls `dw_hdmi_qp_bind()` with its platform device and encoder. The common bridge can then call PHY callbacks while enabling/disabling output or handling HPD. PM code calls suspend/resume with the device and bridge instance.

## Dependencies
The header forward declares `struct device`, `struct drm_encoder`, `struct dw_hdmi_qp`, and `struct platform_device`. It references `enum drm_connector_status` and DRM output color formats through comments/consumer includes.

## Integration points
The main integration point is SoC-specific HDMI glue code that owns IRQ resources, reference clock policy, and PHY hardware. DRM encoder setup receives the bridge returned by the bind implementation indirectly through the private `dw_hdmi_qp` instance.

## Risks
The header does not validate format and `max_bpc` combinations, so unsupported color-depth/color-format advertisements can surface as mode-setting failures. Incorrect IRQ assignment or PHY HPD behavior can break hotplug and CEC. Because the PHY callbacks are optional only by convention, implementation-side null handling matters.

## Test/build signals
Compile-time signals are successful inclusion by QP glue drivers and availability of the implementation symbols. Runtime signals include successful bind, HPD detection through `read_hpd`, suspend/resume without lost state, and mode negotiation respecting `supported_formats` and `max_bpc`.
