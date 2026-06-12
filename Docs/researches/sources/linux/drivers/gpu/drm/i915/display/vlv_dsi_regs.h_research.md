# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi_regs.h

## Purpose
`vlv_dsi_regs.h` defines the Valleyview/Broxton/Geminilake MIPI DSI controller, D-PHY, port-control, FIFO, timing, command, and adapter MMIO registers. It supplies the register contract used by `vlv_dsi.c` and the PLL code.

## Important APIs/Data Structures
- Base helpers: `VLV_MIPI_BASE`, `BXT_MIPI_BASE`, `_MIPI_MMIO_BASE()`, `_MIPI_PORT()`, and `_MMIO_MIPI()`.
- Port/transcoder registers: `VLV_MIPI_PORT_CTRL()`, `BXT_MIPI_PORT_CTRL()`, and BXT `BXT_MIPI_TRANS_*()` timing registers.
- DSI core registers: `MIPI_DEVICE_READY()`, `MIPI_INTR_STAT()`, `MIPI_DSI_FUNC_PRG()`, `MIPI_DPI_RESOLUTION()`, timing count registers, `MIPI_DPI_CONTROL()`, `MIPI_VIDEO_MODE_FORMAT()`, and `MIPI_EOT_DISABLE()`.
- Generic packet path registers: `MIPI_LP_GEN_DATA()`, `MIPI_HS_GEN_DATA()`, `MIPI_LP_GEN_CTRL()`, `MIPI_HS_GEN_CTRL()`, and `MIPI_GEN_FIFO_STAT()`.
- D-PHY timing registers: `MIPI_DPHY_PARAM()`, `MIPI_LP_BYTECLK()`, `MIPI_CLK_LANE_SWITCH_TIME_CNT()`, `MIPI_TLPX_TIME_COUNT()`, and `MIPI_CLK_LANE_TIMING()`.
- BXT/GLK adapter controls: `MIPI_CTRL()` and GLK IO/ULPS/power state bits.

## Control Flow
No runtime control flow is implemented. The macros are consumed by code that sequences DSI packets, timing programming, FIFO polling, device-ready state, and platform-specific IO power transitions.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO register typing and bit helpers.
- Requires callers to maintain `display->dsi.mmio_base` so `MIPI_*` macros resolve to VLV or BXT register spaces correctly.

## Integration Points
- `vlv_dsi.c` uses nearly every group for host transfer, DPI special packets, timing setup, port enable, low-power transitions, and hardware readout.
- `vlv_dsi_pll.c` uses `MIPI_CTRL()` and `MIPI_EOT_DISABLE()` for clock reset behavior and includes this file via `vlv_dsi_pll_regs.h`.
- BXT regulator registers integrate with display power sequencing in the DSI pre/post-disable hooks.

## Risks
- Macros assume only DSI ports A and C; passing other `enum port` values would select the C side of `_MIPI_PORT()`.
- Some register comments are marked `XXX`, indicating incomplete certainty around DBI type-C scope and command/timing behavior.
- The base address is runtime-selected; forgetting to set `display->dsi.mmio_base` before use would target the wrong register range.
- Interrupt bit names include historical typos, so grep-based discovery can miss intended fields.

## Test/Build Signals
- Build coverage comes from DSI source files.
- Runtime validation appears through FIFO timeout logs, packet-send interrupts, D-PHY stop-state checks, and DSI modeset success.
- Register mistakes are best caught on hardware with video mode, command mode, single-link, and dual-link panel configurations.
