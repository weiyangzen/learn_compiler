# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_dpi.c

## Purpose

This file implements the MediaTek DPI/DPINTF bridge driver. It converts DRM display modes and negotiated media-bus formats into DPI timing, polarity, color, clock, pinctrl, and output-format register programming, then exposes the block as a DRM bridge and component.

## Important APIs/Data Structures

- `struct mtk_dpi` stores encoder/bridge objects, downstream bridge/connector, MMIO, clocks, current mode, SoC config, negotiated output format, pinctrl states, and a simple power refcount.
- `struct mtk_dpi_conf` captures SoC-specific clock factors, max pixel clock, supported output formats, direct-pin support, register masks, channel-swap shifts, YUV/CSC bits, pixels per iteration, MMSYS edge-format behavior, HDMI-clocked behavior, and 1T1P output behavior.
- Helper enums model output bit depth, YC mapping, channel swap, and output color format.
- `drm_bridge_funcs` implement attach, mode set/valid, enable/disable, atomic bus-format negotiation, atomic check, state helpers, and debugfs initialization.
- Exported helpers include `mtk_dpi_start`, `mtk_dpi_stop`, and `mtk_dpi_encoder_index`.

## Control Flow

- Probe allocates a DRM bridge object, loads match data, initializes pinctrl sleep/default states, maps MMIO, gets engine/pixel/pll clocks, gets IRQ, finds a downstream bridge from OF graph, adds the bridge, and registers as a component.
- Component bind initializes a simple DRM encoder, computes possible CRTCs, attaches the DPI bridge without creating a connector, creates a bridge connector, and attaches it to the encoder.
- Atomic bus-format helpers advertise supported output formats, accept RGB888 input, and translate the selected bus format into bit depth, channel swap, YC map, and RGB/YUV color mode.
- Bridge enable selects active pins, powers clocks, programs the display mode, and enables the DPI block. Disable powers off and returns pins to GPIO/sleep state.
- `mtk_dpi_set_display_mode()` converts DRM mode to `videomode`, sets PLL/pixel clock unless HDMI supplies the clock, derives sync porch values adjusted by `pixels_per_iter`, handles interlaced and 3D timing variants, programs polarity, framebuffer size, channel limits, bit depth, color conversion, direct-pin settings, dual-edge or 1T1P output, input 2P mode, and reset release.
- Debugfs exposes `dpi_test_pattern` to inspect and set the internal pattern generator.

## Dependencies

- DRM bridge, bridge connector, atomic helper, CRTC, EDID, OF, and simple encoder APIs.
- Linux clock, debugfs, interrupt, media-bus-format, OF graph, pinctrl, platform, and MMSYS APIs.
- Local Mediatek DDP/display/DRM definitions and register macros from `mtk_dpi_regs.h`.

## Integration Points

- `mtk_drm_drv.c` registers `mtk_dpi_driver` and includes DPI/DPINTF component IDs in display paths.
- Downstream panel/bridge drivers negotiate media-bus formats with this bridge.
- MMSYS format configuration is used on SoCs where dual-edge output edge configuration lives outside the DPI block.
- Debugfs allows runtime display test-pattern control under the bridge debugfs root.

## Risks

- Clock programming changes the `videomode` pixel clock and divides timing by `pixels_per_iter`; mistakes here affect both timing registers and mode validity.
- The debugfs write path parses unsigned values but checks `en < 0` and `type < 0`, which are ineffective for `u32`.
- Power refcounting is local and assumes balanced bridge/component start-stop calls; underflow only emits a warning and returns.
- `devm_drm_of_get_bridge()` endpoint fallback supports old device trees, but incorrect graph endpoints can still prevent probe.
- YUV422 matrix selection uses `dpi->mode.hdisplay <= 720` according to source comments, so nonstandard modes around that threshold need visual validation.

## Test/Build Signals

- Build should cover all compatible data initializers and debugfs support.
- Mode tests should cover max-clock rejection, progressive, interlaced, and 3D flag combinations.
- Bus-format tests should cover RGB888, BGR888, dual-edge RGB888, RGB101010, YUYV 8/10/12, and YUV 8/10 output formats where advertised.
- Runtime tests should confirm pinctrl transitions, balanced clock refcounting, correct PLL/pixel clock rates, and debugfs test-pattern writes.
