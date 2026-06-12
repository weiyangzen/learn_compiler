# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.c

## Purpose
This file provides the shared core for Ilitek ILI9806E panel drivers. It centralizes panel registration, transport storage, regulator/reset power sequencing, and exported helpers used by the DSI and SPI transport-specific files.

## Important APIs/data structures
`struct ili9806e` stores an opaque transport pointer, `drm_panel`, supply count and up to two bulk supplies, and reset GPIO. Exported functions are `ili9806e_get_transport`, `ili9806e_power_on`, `ili9806e_power_off`, `ili9806e_probe`, and `ili9806e_remove`.

`ili9806e_probe` accepts a `struct device`, transport pointer, caller-provided `drm_panel_funcs`, and connector type, allowing DSI and SPI variants to share lifetime and power infrastructure while keeping bus-specific callbacks outside the core.

## Control flow
Transport probe calls `ili9806e_probe`, which allocates the core state, stores it as device driver data, stores the transport pointer, sets up mandatory `vdd`, conditionally adds `vccio` for Densitron and Ortustech DSI compatibles, obtains regulators and reset GPIO, initializes the DRM panel, binds an OF backlight, optionally sets `prepare_prev_first`, and registers the panel.

`ili9806e_power_on` asserts reset, enables all configured supplies, waits 10-20 ms, deasserts reset, and waits again. `ili9806e_power_off` asserts reset and disables supplies. Remove unregisters the panel.

## Dependencies
The core depends on DRM panel APIs, regulator bulk APIs, GPIO consumer APIs, OF compatibility checks, device properties, export symbols, and module infrastructure.

## Integration points
`panel-ilitek-ili9806e-dsi.c` and `panel-ilitek-ili9806e-spi.c` include this core header and call exported functions. Board integrations provide reset GPIO, `vdd`, optional `vccio`, and optional backlight. The caller supplies connector type so the same core can register DSI or DPI panels.

## Risks
The supply list has capacity for two regulators, so adding more compatible-specific rails requires structure changes. The optional `vccio` logic is hard-coded to two compatibles in the core, coupling core behavior to transport-panel compatibles. `ili9806e_probe` manually uses `drm_panel_init` rather than `devm_drm_panel_alloc`, so removal must happen through `ili9806e_remove`.

## Test/build signals
Build signal is successful symbol export and linking with both DSI and SPI transport modules. Runtime signals include correct supply count per compatible, successful reset GPIO acquisition, backlight binding, panel registration, and power-on/off sequencing invoked by transport callbacks.
