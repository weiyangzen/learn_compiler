# Research: sources/linux/drivers/gpu/drm/bridge/parade-ps8640.c

## Purpose
Implements the Parade PS8640 MIPI-DSI to eDP bridge driver. It exposes the chip as a DRM bridge with a DP AUX channel, creates the upstream MIPI DSI peripheral, links to the downstream panel bridge, manages the chip's multi-address I2C register pages, and controls runtime power sequencing for reset, regulators, HPD wait, video enable, and AUX transactions.

## Important APIs/data structures
The central state is `struct ps8640`, which owns the `drm_bridge`, downstream `panel_bridge`, `drm_dp_aux`, `mipi_dsi_device`, per-page I2C clients/regmaps, two regulators, reset/powerdown GPIOs, a device link, and the `aux_lock`. Register page identity is modeled by `enum page_addr_offset`, and video control uses `enum ps8640_vdo_control`. Key callbacks are `ps8640_bridge_attach()`, `ps8640_atomic_pre_enable()`, `ps8640_atomic_post_disable()`, `ps8640_aux_transfer()`, and `ps8640_wait_hpd_asserted()`. Probe-side setup is split through `ps8640_bridge_get_dsi_resources()` and `ps8640_bridge_link_panel()`.

## Control flow
`ps8640_probe()` allocates bridge state, gets regulators and GPIOs, discovers the input DSI host from graph port 0, creates dummy I2C clients for pages 1-7, initializes per-page regmaps, initializes the AUX object, enables runtime PM autosuspend, and either populates an AUX bus or directly links the panel on graph port 1. Runtime resume enables supplies, toggles powerdown/reset with the chip-specific double-reset sequence, records that a post-HPD delay is needed, and waits for MCU readiness. AUX transfers take `aux_lock`, runtime-resume the bridge, wait for the pseudo-HPD GPIO9 bit, program SWAUX address/length/request registers, push or pull FIFO bytes, translate chip status into DP AUX replies, then autosuspend. Atomic pre-enable waits for HPD, disables MCS, enables I2C bypass for panel EDID, and enables video; post-disable disables video and forces runtime suspend while excluding concurrent AUX access.

## Dependencies
Depends on Linux I2C, regmap, regulators, GPIO descriptors, runtime PM, OF graph helpers, and DRM bridge/panel/atomic helpers. DP integration uses `drm_dp_aux`, `drm_dp_aux_bus`, and AUX message definitions. MIPI input uses `drm_mipi_dsi` registration and attach helpers. Downstream display discovery depends on DT graph ports and optional AUX-bus children.

## Integration points
The bridge attaches only with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, registers a DP AUX adapter for eDP panel EDID/DDC traffic, and then attaches the downstream panel bridge after itself in the encoder chain. `devm_of_dp_aux_populate_bus()` allows eDP panels below an AUX bus node, while `ps8640_bridge_link_panel()` handles the direct graph-panel case. Runtime PM is coordinated with DRM atomic enable/disable and AUX access so EDID reads and display enable do not repeatedly power-cycle the slow bridge.

## Risks
The AUX path is timing-sensitive: HPD is inferred from a firmware-controlled GPIO9 register bit, first-HPD access adds a 50 ms delay, and resume has a conservative 200 ms MCU delay. Failure to hold `aux_lock` around runtime PM transitions can race AUX transfers against forced suspend. The chip uses eight adjacent I2C addresses, so adapter/address conflicts or partial dummy-client setup failures can break probing. The checked-in source contains an apparent duplicate `regmap_bulk_write()` line in `ps8640_aux_transfer_msg()` and an extra closing brace after `ps8640_bridge_funcs`, which are direct build-risk signals in this file.

## Test/build signals
Build coverage should include the I2C module, DRM bridge helpers, DP AUX bus, and MIPI DSI APIs. Runtime signals are successful probe with all eight regmaps, successful DSI attachment, AUX registration, panel EDID reads over AUX/I2C bypass, HPD wait completion, and clean atomic pre-enable/post-disable power behavior. Practical validation needs a PS8640 board because the HPD, MCU-delay, reset, and AUX FIFO behavior is hardware-specific.
