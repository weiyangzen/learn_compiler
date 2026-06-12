# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_dsi.c

## Purpose

This file implements the Meson DRM DSI encoder bridge. It sits upstream of the DW MIPI DSI bridge and configures the Meson ENCL encoder path for panel output during atomic enable/disable.

## Important APIs/Data Structures

- `struct meson_encoder_dsi` contains the DRM encoder, bridge, and Meson private state.
- `meson_encoder_dsi_bridge_funcs` provides attach, atomic enable, atomic disable, and atomic state helper callbacks.
- Public functions are `meson_encoder_dsi_probe()` and `meson_encoder_dsi_remove()`.

## Control Flow

Probe allocates a DRM bridge object, finds the DSI transceiver bridge through OF graph port 2 endpoint 0, adds the Meson DSI bridge, creates a simple `DRM_MODE_ENCODER_DSI` encoder, attaches the bridge, and records it in `priv->encoders[MESON_ENC_DSI]`. The bridge attach callback chains the encoder to `bridge.next_bridge`. Atomic enable retrieves the new connector and CRTC state, calls `meson_venc_mipi_dsi_mode_set()` for the adjusted mode, loads gamma, disables ENCL while changing registers, enables the ENCL VFIFO path, disables ENCL test mode, disables the OSD1 matrix wrapper bit, and enables ENCL video. Atomic disable turns off ENCL video and re-enables the OSD1 matrix wrapper bit.

## Dependencies

The file uses DRM atomic helper, simple encoder, bridge and bridge connector headers, OF graph, Meson VENC, VCLK, register definitions, and `meson_encoder_dsi.h`.

## Integration Points

The downstream bridge is expected to be the Meson DW MIPI DSI host from `meson_dw_mipi_dsi.c`, followed by a panel bridge. The encoder relies on `meson_venc_mipi_dsi_mode_set()` for detailed ENCL timings and on `meson_encl_load_gamma()` for panel gamma state. It shares `priv->io_base` register writes with the rest of the display pipeline.

## Risks

There is no custom mode validation in this bridge, so invalid panel timings must be rejected downstream or by VENC helpers. A missing DSI transceiver is logged as an error but returns success with no DSI encoder. The matrix-wrapper enable/disable semantics are fragile because the DSI path clears bit 0 on enable and restores it on disable; interactions with other outputs must be validated.

## Test/Build Signals

Build requires DRM bridge helpers and Meson VENC symbols. Runtime validation should include graph probe ordering, bridge chain construction, DSI panel modes, ENCL enable/disable, gamma load, and mode changes while the panel bridge is attached.
