# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dsi.h

## Purpose

`dsi.h` is the private interface and register map for the OMAP DSS DSI driver. It defines DSI protocol/PHY/PLL register descriptors, interrupt masks, DSI timing/configuration types, PLL/clock calculation context, SoC quirk data, lane mapping structures, ISR tables, and the full `struct dsi_data` state used by `dsi.c`.

## Important APIs/Data Structures

- `struct dsi_reg` and `DSI_REG()` identify a register by module (`DSI_PROTO`, `DSI_PHY`, or `DSI_PLL`) and offset.
- Register macros cover protocol engine registers, virtual-channel registers, DSIPHY SCP registers, and DSI PLL SCP registers.
- IRQ masks define global DSI errors, virtual-channel events/errors, and ComplexIO lane errors.
- `enum omap_dss_dsi_mode`, `enum omap_dss_dsi_trans_mode`, `struct omap_dss_dsi_videomode_timings`, and `struct omap_dss_dsi_config` describe command/video mode and derived DSI timings.
- `struct dsi_clk_calc_ctx` carries inputs and outputs for PLL, DISPC, LP clock, and videomode calculations.
- `struct dsi_of_data` and `enum dsi_quirks` describe SoC generation, PLL hardware table, module IDs, max frequencies, and hardware quirks.
- `struct dsi_data` aggregates all runtime state, including locks, IRQ state, clocks, regulators, MIPI host, DSI client, lanes, cached configs, DSS output, DRM bridge, debugfs handles, and deferred work.

## Control Flow

This header does not execute control flow directly. It supports `dsi.c` by providing the types and constants used in probe, register access, IRQ programming, PLL configuration, lane setup, command transfers, video output, mode calculation, bridge callbacks, and runtime PM.

## Dependencies

- Includes `drm/drm_mipi_dsi.h` for `enum mipi_dsi_pixel_format`, `struct mipi_dsi_host`, and `struct mipi_dsi_device`.
- Uses DSS and DRM concepts declared elsewhere, including `struct dss_device`, `struct dss_pll`, `struct dispc_clock_info`, `struct omap_dss_device`, `struct drm_bridge`, GPIO/workqueue/timer-related types, and kernel synchronization primitives.

## Integration Points

- The register macros are consumed by local `dsi_read_reg()`/`dsi_write_reg()` in `dsi.c`.
- `struct omap_dss_dsi_config` is populated from attached MIPI DSI client mode flags and used by the DSI clock calculators.
- `struct dsi_data.output` and `struct dsi_data.bridge` connect DSI hardware state to omapdss and DRM bridge registration.
- PLL fields in `struct dsi_data` connect to shared DSS PLL helpers in `dss.h`/PLL implementation files.

## Risks

- The register and bit definitions are tightly coupled to OMAP TRM layouts; incorrect offsets or bit masks would cause silent hardware misprogramming.
- Several state fields are protected by different locks (`lock`, `bus_lock`, `irq_lock`, `errors_lock`, and audio-independent work/timer state), so users must follow `dsi.c` locking expectations.
- `DSI_MAX_NR_ISRS` is only two, so adding new wait paths may exhaust ISR slots if not audited.
- `struct dsi_data` is broad and shared across probe, IRQ, bridge, host, and power paths; changes can easily cross subsystem boundaries.

## Test/Build Signals

- Header compile coverage comes from building `dsi.c` under `CONFIG_OMAP2_DSS_DSI`.
- Static validation should confirm all register macros map to the correct module base and that new code includes this header only within the DSS DSI implementation boundary.
- Runtime validation is indirect through successful DSI probe, IRQ handling, mode set, transfers, and debugfs dumps.
