# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8qm-ldb.c

## Purpose

This file implements the i.MX8QM LVDS Display Bridge/Pixel Mapper driver. It builds on the shared i.MX LDB helper, adds i.MX8QM PHY and clock handling, supports single-link and odd-even dual-link LVDS, and exposes DRM bridge callbacks for bus-format negotiation and atomic modesets.

## Important APIs/Data Structures

- `struct imx8qm_ldb_channel` wraps `struct ldb_channel` with an LVDS PHY pointer.
- `struct imx8qm_ldb` wraps `struct ldb` with device, per-channel wrappers, pixel/bypass clocks, and active channel index.
- `imx8qm_ldb_set_phy_cfg()` fills LVDS PHY options for single or split-link operation.
- `imx8qm_ldb_bridge_funcs` combines common LDB helper callbacks with i.MX8QM-specific atomic check, mode set, enable/disable, bus-format callbacks, and mode validation.
- `imx8qm_ldb_bus_output_fmts` advertises supported LVDS output formats plus fixed fallback.

## Control Flow

- Probe allocates the main state and two bridge-backed channel objects, gets pixel and bypass clocks, initializes the common `struct ldb`, calls `ldb_init_helper()`, determines single versus dual-link mode, validates dual-link odd-even pixel order, gets LVDS PHYs, finds downstream bridges, enables runtime PM, and registers available channel bridges.
- Atomic check calls the helper to save negotiated bus formats, derives DI clock, validates the active channel PHY, and validates the paired slave PHY for split link.
- Mode set resumes runtime PM, initializes/configures PHYs, sets pixel and bypass clock rates, sets VSYNC polarity and data-width bits, calls the common mode-set helper, and programs sync polarity bits in `SS_CTRL`.
- Atomic enable enables clocks, selects DI0 for enabled channels, powers PHYs, and writes the common LDB control register.
- Atomic disable clears bridge enable bits, powers PHYs off, disables clocks, and drops runtime PM.
- Runtime resume resets the LDB control register to default.

## Dependencies

- Shared `imx-ldb-helper.h` helpers and bit definitions.
- DRM bridge, connector, atomic state, FourCC/media bus format helpers, and LVDS dual-link OF helpers.
- Linux clocks, PHY, runtime PM, syscon regmap, OF graph, and platform driver APIs.

## Integration Points

- Device tree compatible is `fsl,imx8qm-ldb`.
- Available child channel nodes determine which channel bridges are registered.
- Each channel uses a `lvds_phy` PHY reference and downstream bridge from its graph.
- Dual-link mode requires both channels and `DRM_LVDS_DUAL_LINK_ODD_EVEN_PIXELS`.
- The control register offset is fixed to `0xe0` for this block.

## Risks

- Dual-link even-odd order is rejected; DT mistakes fail probe.
- `ldb->ldb_ctrl` is a persistent shadow register combined by helper and platform code, so stale bits across mode changes are a risk.
- `pm_runtime_get_sync()` error paths log but continue into PHY/clock programming in mode set.
- Split-link mode configures and powers two PHYs; partial failures are logged but do not fully unwind.
- Mode validation allows 300 MHz only for split link and 150 MHz for single link, so clock-rate assumptions are encoded in software.

## Test/Build Signals

- Build requires `CONFIG_DRM_IMX8QM_LDB` and the shared LDB helper.
- Probe should cover no-channel, single-channel, and dual-channel DT layouts.
- Atomic tests should verify PHY validation, clock rate programming, SPWG/JEIDA/18-bit bus formats, and sync polarity bits.
- Runtime PM tests should confirm the control register resets on resume and clocks/PHYs balance across enable/disable.
