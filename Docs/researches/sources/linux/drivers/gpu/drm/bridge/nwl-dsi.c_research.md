# Research: sources/linux/drivers/gpu/drm/bridge/nwl-dsi.c

## Purpose
This file implements the Northwest Logic MIPI DSI host controller and DRM bridge used on i.MX8 platforms. It registers a MIPI DSI host for panel/bridge command transfers, exposes a DRM bridge for video pipeline attachment, programs DSI host/DPI timing registers, configures the external MIPI D-PHY, manages clocks/resets/runtime PM, and handles packet TX/RX interrupts.

## Important APIs/Data Structures
- `struct nwl_dsi` contains the DRM bridge, MIPI DSI host, PHY and configuration, regmap, IRQ, reset controls, input mux, DSI clocks, lane/format/mode state, error latch, and active transfer pointer.
- `struct nwl_dsi_transfer` tracks one packet transfer, completion, direction, BTA requirement, command byte, RX word count, and byte counters.
- `nwl_dsi_host_ops` implements MIPI DSI host attach and transfer.
- `nwl_dsi_bridge_funcs` implements atomic check/enable/disable, mode set/valid, input bus format negotiation, state helpers, and attach.
- `nwl_dsi_regmap_config` maps 16-bit register offsets with 32-bit values and stride 4.

## Control Flow
Probe allocates bridge state, parses DT resources for PHY, clocks, mux, MMIO regmap, IRQ, and reset controls, requests IRQ, registers the MIPI DSI host, applies SoC errata quirks, sets bridge metadata/timings, enables runtime PM, selects LCDIF or DCSS input through the mux based on graph endpoints, and registers the DRM bridge.

MIPI DSI host attach records lane count, pixel format, and mode flags from the peripheral. Host transfer creates a DSI packet, sets send/receive direction, enables the RX escape clock, writes payload/header/control registers, waits for completion from IRQ handling, and returns transmitted or received byte count. IRQ handling reports FIFO/HS timeout errors and completes TX/RX transfers when packet-done or RX flags appear.

Mode set computes D-PHY parameters, stores adjusted mode, resumes runtime PM, enables LCDIF/core clocks, deasserts PCLK reset, initializes PHY/host/DPI, then deasserts ESC and BYTE resets. Atomic enable deasserts DPI reset so pixels flow; atomic disable powers down PHY, asserts resets, disables clocks, and releases runtime PM.

## Dependencies
- Kernel subsystems: platform driver, regmap MMIO, clock/reset/mux/PHY frameworks, runtime PM, IRQ, MIPI DSI host, DRM bridge/OF helpers, OF graph, and SoC matching.
- Header `nwl-dsi.h` defines all host/DPI/packet/IRQ register offsets and bitfields used here.
- Compatible string is `fsl,imx8mq-nwl-dsi`.
- Kconfig symbol is `CONFIG_DRM_NWL_MIPI_DSI`; Makefile target is `nwl-dsi.o`.

## Integration Points
- Upstream display source is selected from DT input endpoint 0: LCDIF endpoint 0 or DCSS endpoint 1.
- Downstream panel/bridge is found at graph port 1 endpoint 0 via `devm_drm_of_get_bridge()`.
- DSI peripheral drivers call into the registered MIPI DSI host for DCS/generic command transfers.
- The DRM bridge enforces active-high sync in atomic check for LCDIF/NWL compatibility.

## Risks
- Reset ordering is hardware-specific and comments note a mismatch with panel bridge command timing: panel DSI setup currently occurs after some steps that hardware documentation would prefer earlier.
- The transfer path uses a single `dsi->xfer` pointer without an explicit lock; concurrent transfers would be unsafe.
- The i.MX8MQ E11418 workaround switches HS/LP selection for payloads with problematic zero patterns.
- Error handling uses a latched `dsi->error`; callers must clear and check it through helper return values.
- Runtime PM/clocks/resets have multiple early exits; imbalance bugs are possible in partial mode-set failures.

## Test/Build Signals
- Build with `CONFIG_DRM_NWL_MIPI_DSI`, MIPI DSI, DRM panel bridge, PHY, mux, clock, reset, runtime PM, regmap MMIO, and OF graph support.
- Probe tests should cover missing PHY/clocks/mux/resets/IRQ, LCDIF vs DCSS mux selection, and downstream panel deferral.
- Runtime tests should validate DCS writes and reads, RX short/long packets, timeout handling, IRQ completion, mode clock limits, non-continuous clock mode, reset sequencing, and suspend/remove cleanup.
