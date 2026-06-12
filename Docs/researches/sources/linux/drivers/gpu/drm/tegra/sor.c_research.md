# Research: sources/linux/drivers/gpu/drm/tegra/sor.c

## Purpose
This file implements the Tegra SOR platform driver, covering HDMI, DisplayPort, and eDP/LVDS-style output paths for Tegra display hardware. It owns SOR register programming, clocks, resets, I/O pad power, regulators, DP link training, HDMI 2.0 scrambling/SCDC handling, audio handoff, debugfs register/CRC views, and host1x/DRM connector and encoder registration.

## Important APIs/Data Structures
- `struct tegra_sor` is the main device state: host1x client, `tegra_output`, MMIO base, clocks, reset, DP AUX/link state, HDMI SCDC work, SoC data, regulators, and current HDA audio format.
- `struct tegra_sor_soc` describes per-SoC capability flags, register offsets, HDMI production settings, XBAR/lane maps, and DP training tables.
- `struct tegra_sor_state` extends `drm_connector_state` with link speed, pixel clock, and bits per color used by atomic checks and enable paths.
- `tegra_sor_hdmi_enable()` and `tegra_sor_dp_enable()` are the main encoder enable paths; matching disable functions unwind links, clocks, pads, and panels.
- `tegra_sor_compute_config()` and `tegra_sor_apply_config()` calculate and program DP transfer-unit, watermark, and blanking-symbol values.
- `tegra_sor_dp_link_ops` connects DRM DP link training callbacks to SOR training-pattern and link-configuration register writes.
- `tegra_sor_probe()`, `tegra_sor_init()`, and `tegra_sor_exit()` bridge platform-device probing to host1x client registration and DRM connector/encoder setup.

## Control Flow
Probe allocates `struct tegra_sor`, copies SoC HDMI settings, discovers a DPAUX phandle when present, selects HDMI or DP operations, parses DT interface/XBAR data, probes common output state, enables required regulators, maps MMIO, requests IRQ, obtains reset and clocks, forces the output clock to a safe parent, enables runtime PM, optionally registers a local pad clock, and finally registers the host1x client.

During host1x initialization, the driver chooses connector and encoder types based on AUX/panel/HDMI support, initializes connector helpers and simple encoder helpers, attaches the encoder, registers the connector, initializes the Tegra output, attaches DP AUX if used, performs a reset handoff sequence, and enables the module, safe, and DP clocks.

HDMI enable resumes the host1x client, selects safe clocks, powers the pad and PLL, programs lane sequencing, link speed, XBAR, clock parents, HDMI control, AVI infoframe, production PLL/lane settings, color depth, SOR owner/timing state, powers and attaches the SOR, enables the display-controller SOR output, starts SCDC for high TMDS clocks, and prepares HDA audio presence. HDMI disable stops audio/SCDC, detaches, disables the display path, powers down the SOR, disables the pad, and suspends the host1x client.

DP enable resumes the client, enables the pad and AUX, probes and filters link rates, chooses a link, prepares panels, powers PLLs, configures DP protocol and XBAR, trains the link through DRM DP helpers, powers the link, computes DP stream config, applies mode timing, handles eDP panel PWM/CSTM setup, powers and attaches the SOR, enables the display path, and enables the panel. DP disable reverses panel, link, SOR, pad, AUX, and runtime state.

## Dependencies
The file depends on Tegra DRM output/DC/HDA helpers, host1x client runtime hooks, DRM connector/encoder/atomic helpers, DRM DP link/AUX/SCDC helpers, HDMI infoframe packing, Linux clock/reset/regulator/runtime-PM APIs, debugfs, IRQ handling, and SoC I/O pad power controls. It also depends on register definitions in `sor.h` and tracing from `trace.h` through `tegra_sor_readl()` and `tegra_sor_writel()`.

## Integration Points
SOR registers as a `platform_driver` named `tegra-sor` with OF matches for Tegra124, Tegra132, Tegra210, Tegra186, and Tegra194 variants. It integrates into the Tegra DRM device through `tegra_output_init()`, `tegra_output_find_possible_crtcs()`, connector registration, and host1x client callbacks. DP modes use a `drm_dp_aux` found from DT; HDMI modes use SCDC and infoframe helpers. Audio integration is interrupt-driven through HDA scratch registers and calls the per-output audio enable/disable hooks.

## Risks
The enable paths are hardware-sequence sensitive and contain several `XXX` comments for undocumented timing, XBAR, LVDS, and preamble behavior. Many errors in enable paths are logged but do not always abort immediately, so partial programming can continue after failed AUX, link training, power, or clock operations. The DP TU/watermark calculation clamps values when it cannot find an ideal configuration, which can hide marginal modes. HDMI settings are frequency-table driven; missing table coverage rejects the mode late in the enable sequence. Reset ownership is conditional on power-domain behavior, so reset handoff can differ across platforms. SCDC delayed work must be stopped before disabling HDMI to avoid stale DDC/SCDC operations.

## Test/Build Signals
Build coverage requires Tegra DRM, host1x, DP AUX, regulator, reset, clock, HDMI infoframe, and tracing headers to agree with the register definitions. Runtime signals include successful host1x client registration, connector appearance for HDMI/DP/eDP, DP AUX probe and link training success, HDMI AVI infoframe and SCDC operation for high-clock modes, HDA scratch IRQ audio toggling, debugfs `crc` and `regs` reads on active CRTCs, and clean suspend/resume and remove paths without leaked AUX device references or enabled clocks.
