# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.c

## Purpose
This file wraps the Synopsys DesignWare HDMI bridge for Allwinner sun8i/sun50i SoCs. It provides the DRM component, TMDS clock programming, CRTC routing, PHY integration, mode validation quirks, and module registration for the companion PHY driver.

## Important APIs/Data Structures
- `struct sun8i_dw_hdmi` stores the encoder, DW HDMI handle, PHY, TMDS clock, reset, regulator, platform data, and quirks.
- `struct sun8i_dw_hdmi_quirks` supplies mode validation and DRM infoframe selection.
- `sun8i_dw_hdmi_find_possible_crtcs()` handles direct TCON routing and TCON TOP fan-out.
- `sun8i_dw_hdmi_bind()` creates the encoder, powers resources, gets/initializes PHY, fills `dw_hdmi_plat_data`, and calls `dw_hdmi_bind()`.

## Control Flow
Probe registers a component. Bind verifies DT, allocates state, resolves possible CRTCs, enables regulator/reset/TMDS clock, finds the PHY through the `phys` phandle, initializes it, creates a TMDS encoder, installs PHY ops/tables into DW HDMI platform data, and binds the DW HDMI core. Unbind reverses DW HDMI, PHY, clock, reset, and regulator state. Module init registers both HDMI and PHY platform drivers.

## Dependencies
The file depends on Linux component, clk, reset, regulator, OF graph, platform driver APIs, DRM simple encoder, DW HDMI bridge APIs, and optional TCON TOP matching.

## Integration Points
It calls `sun8i_hdmi_phy_get()`, `sun8i_hdmi_phy_init()`, `sun8i_hdmi_phy_set_ops()`, and `sun8i_hdmi_phy_deinit()`. TCON TOP integration reads port 4 fan-out to compute possible CRTCs.

## Risks
Failure after `dw_hdmi_bind()` requires careful cleanup boundaries. Possible CRTC discovery differs when a TCON TOP node sits between HDMI and TCONs. Mode caps differ substantially between A83T and H6. Resource enable order must satisfy both DW HDMI and Allwinner PHY requirements.

## Test/Build Signals
Build signals include successful DW HDMI bridge linkage and paired PHY driver registration. Runtime signals include connector creation by DW HDMI, accepted modes within variant caps, TMDS clock set on mode-set, and clean bind/unbind with regulator/reset state restored.
