# Research: sources/linux/drivers/gpu/drm/tegra/dsi.c

## Purpose

`dsi.c` implements the Tegra MIPI DSI controller as both a DRM output encoder/connector and a Linux MIPI DSI host. It handles panel attachment, D-PHY timing, byte/pixel clock derivation, DSI video/command mode packet sequencing, host transfers, ganged dual-controller operation, runtime PM, and host1x client integration.

## Important APIs and Data Structures

- `struct tegra_dsi` stores host1x client state, shared `tegra_output`, MMIO base, reset/clocks/regulator, DSI mode flags/format/lanes, MIPI calibration device, `mipi_dsi_host`, FIFO depths, and master/slave links for ganged mode.
- `struct tegra_dsi_state` extends `drm_connector_state` with D-PHY timing, period, vrefresh, lane count, pixel/byte clocks, Tegra hardware format, and pixel-format multiplier/divider.
- DRM connector funcs provide custom reset/duplicate state plus shared Tegra output detect/get-modes/destroy.
- Encoder helper funcs implement disable, enable, and atomic clock/timing check.
- MIPI host ops implement device attach/detach and `tegra_dsi_host_transfer()`.
- Static packet-sequence tables program video non-burst sync pulse, video non-burst sync event, and command-mode transfer patterns.

## Control Flow

Probe allocates the controller, discovers ganged slave from `nvidia,ganged-mode`, probes shared output resources, initializes default DSI mode parameters, gets reset/clocks/regulator/MMIO/MIPI calibration resources, configures clock parentage, registers the MIPI DSI host, enables runtime PM, and registers as a host1x client. Host1x init creates connector/encoder objects for non-slave controllers, attaches them, registers the connector, initializes shared output state, and sets possible CRTCs.

Atomic check derives pixel clock from mode, computes format multiplier/divider and lane count including ganged partner, computes byte clock and rounded PLL bit clock, validates default D-PHY timing, halves the PLL rate as required by the hardware path, computes shift-clock divider, and stages the DC clock setup through `tegra_dc_state_setup_clock()`.

Encoder enable resumes host1x/runtime resources, enables MIPI calibration, calibrates pads, prepares slave first when needed, programs timeouts and PHY timing, prepares the panel, configures DSI packet/control registers, enables the DC DSI output bit, commits DC state, enables the DSI power-control bit, and finally enables the panel. Disable performs the reverse: panel disable, video disable, clears DC DSI output bit, waits for idle, soft-resets DSI, unprepares panel, powers down DSI, disables ganged mode, disables MIPI calibration, and suspends host1x.

Host transfer creates a MIPI packet, validates FIFO capacity, resets FIFO on underflow/overflow, powers the controller, configures host control with HS/LPM, BTA, ECC/CRC, FIFO selection, writes packet header and payload, triggers transmission, optionally waits for and parses ACK/read response, and returns bytes transmitted or received.

## Dependencies

This file depends on Linux clock, reset, PM runtime, regulator, platform, OF, host1x, and Tegra MIPI calibration APIs. DRM dependencies include atomic helper, debugfs, MIPI DSI, panel, simple encoder, and probe helpers. Local dependencies are `dc.h`, `drm.h`, `dsi.h`, `mipi-phy.h`, and `trace.h`.

## Integration Points

- Registered as `tegra_dsi_driver` for Tegra114, Tegra124, Tegra132, and Tegra210 DSI compatibles.
- Uses `tegra_output_probe/init/exit/remove()` for shared connector/panel/HPD handling.
- Uses `tegra_dc_readl/writel`, `tegra_dc_commit()`, and `tegra_dc_state_setup_clock()` to coordinate encoder state with the display controller.
- Exposes a `mipi_dsi_host` so panel/peripheral drivers can attach and send DCS/generic commands.
- Uses `tegra_mipi_request/enable/start_calibration/finish_calibration/disable/free()` for D-PHY calibration.

## Risks

- `tegra_dsi_prepare()` logs MIPI enable/calibration failures but still returns success after those failures, so later enable steps may proceed on bad PHY state.
- `tegra_dsi_read_response()` appears to index the RX buffer as `rx[j + k]` after already offsetting `rx = msg->rx_buf + j`, which risks writing beyond the intended offset for long responses.
- Ganged mode assumes symmetric left/right split and has TODOs for other layouts.
- Packet length arithmetic subtracts fixed DSI overhead values; invalid or very small porch values could underflow unsigned lengths.
- Panel prepare/enable return values are not checked in the enable path.
- Host transfers manipulate power/control registers directly and can race with modeset expectations if called at inappropriate times by panel drivers.

## Test and Build Signals

Build signals include `CONFIG_DRM_TEGRA`, MIPI DSI host APIs, Tegra MIPI calibration APIs, and the register macros from `dsi.h`. Runtime signals include MIPI host registration, panel attach/detach HPD events, atomic-check errors for unsupported formats or invalid D-PHY timing, DSI debugfs register access when the CRTC is active, transfer timeouts, unhandled response-type logs, idle timeout logs, and visible panel bring-up across video and command modes.
