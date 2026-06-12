# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_hdmi.c

## Purpose

This file implements the Meson HDMI encoder bridge upstream of the DesignWare HDMI transceiver. It validates modes against VENC and VCLK capabilities, negotiates bus formats, programs VENC HDMI timing and VPU HDMI format registers, manages the bridge connector, and integrates CEC physical-address notification.

## Important APIs/Data Structures

- `struct meson_encoder_hdmi` contains the DRM encoder, bridge, bridge connector, Meson private pointer, selected output bus format, and CEC notifier.
- `meson_encoder_hdmi_bridge_funcs` implements attach/detach, mode validation, HPD notification, atomic enable/disable/check, bus-format negotiation, and bridge state helpers.
- `meson_encoder_hdmi_out_bus_fmts` advertises YUV444, YUV422, and YUV420 media bus formats.
- Public lifecycle functions are `meson_encoder_hdmi_probe()` and `meson_encoder_hdmi_remove()`.

## Control Flow

Probe finds the HDMI transceiver bridge from OF graph port 1 endpoint 0, creates a TMDS encoder, attaches the Meson bridge without a connector, creates a bridge connector, resets connector state, attaches HDR metadata property on capable SoCs, attaches fixed max-bpc 8, enables YCbCr 4:2:0 support, and registers a CEC notifier against the downstream platform device. Mode validation rejects sink-incompatible high-TMDS modes, checks non-CEA modes through VENC and DMT VCLK helpers, and checks CEA VIC modes through VENC supported-VIC and VCLK table matching. Atomic check stores the chosen output bus format and flags mode changes on HDR metadata updates. Atomic enable configures VENC color mapping, YUV420 state, VCLK, VPU HDMI format conversion, and finally ENCI or ENCP video enable. Disable disconnects the HDMI source mux and turns off both ENCI and ENCP video.

## Dependencies

The file depends on DRM bridge/connector/mode helpers, CEC notifier APIs, OF graph/platform lookup, media bus formats, V4L2 color encoding constants, and Meson `meson_vclk.h`, `meson_venc.h`, `meson_registers.h`, and `meson_drv.h`.

## Integration Points

It forms `encoder -> Meson HDMI bridge -> dw-hdmi bridge -> connector bridge`. It coordinates with `meson_dw_hdmi.c` for PHY/HPD and with `meson_vclk.c` and VENC helpers for clock and timing programming. HPD notification reads EDID through the downstream bridge to update CEC physical address.

## Risks

The connector is fixed to max bpc 8, so deep-color modes are intentionally unavailable. YUV420 clock math depends on `output_bus_fmt` selected by atomic bus-format negotiation; a missing or unexpected format can lead to wrong VCLK or VPU format setup. CEC physical address handling is marked FIXME because it rereads EDID rather than using connector display info updated by the standard path. Missing transceiver returns success with no HDMI encoder.

## Test/Build Signals

Build requires DRM bridge connector, CEC notifier, Meson VENC/VCLK, and DW HDMI support elsewhere. Runtime tests should cover CEA and DMT mode validation, YUV444/YUV422/YUV420 format selection, HDR metadata property mode-change behavior, HPD/EDID/CEC updates, ENCI 480i/576i modes, ENCP progressive modes, and connector teardown.
