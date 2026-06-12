# Research: sources/linux/drivers/gpu/drm/bridge/parade-ps8622.c

## Purpose
This file implements the Parade PS8622/PS8625 eDP-to-LVDS bridge driver. It controls power/reset/sleep sequencing, writes a large chip configuration over paged I2C addresses, supports optional internal PWM backlight control, configures lane count, and attaches to a downstream LVDS panel bridge.

## Important APIs/Data Structures
- `struct ps8622_bridge` stores I2C client, DRM bridge, downstream panel bridge, optional 1.2 V regulator, optional backlight device, sleep/reset GPIOs, maximum and selected lane counts, and enable state.
- `ps8622_set()` performs a one-register write to `client->addr + page`.
- `ps8622_send_config()` writes the required analog, link, DPCD, PWM, LVDS, SSC, and HPD configuration sequence.
- `ps8622_bridge_funcs` implements pre-enable, disable, post-disable, and attach.
- I2C IDs encode maximum lane count: PS8622 supports 1 lane and PS8625 supports 2 lanes.

## Control Flow
Probe allocates bridge state, finds downstream panel bridge from graph port 0, gets optional `vdd12` regulator, acquires required `sleep` and `reset` GPIOs, reads or defaults `lane-count`, registers an internal backlight unless `use-external-pwm` is present, sets bridge type to LVDS, registers the bridge, and stores client data.

Pre-enable powers and resets the chip with datasheet-derived timing: assert reset low, enable regulator if present, deassert sleep, wait the T1/T2 combined range, release reset, wait 20 ms, send full configuration, and mark enabled. Disable waits for PWM-off timing after panel disable. Post-disable clears enabled state, asserts sleep, disables regulator, waits rail fall time, asserts reset, and waits power-off timing. Attach forwards to the panel bridge.

## Dependencies
- Kernel subsystems: I2C, GPIO, regulator, backlight, DRM bridge/panel bridge, OF graph, atomic helpers.
- Compatible strings are `parade,ps8622` and `parade,ps8625`; I2C IDs carry lane count metadata.
- Kconfig symbol is `CONFIG_DRM_PARADE_PS8622`; Makefile target is `parade-ps8622.o`.

## Integration Points
- Upstream encoder attaches to this bridge, which then attaches the panel bridge.
- Internal backlight is a Linux backlight device named `ps8622-backlight` and writes brightness to DPCD/PWM register page 1.
- Device-tree `lane-count` and `use-external-pwm` properties alter link and backlight configuration.

## Risks
- `ps8622_attach()` ignores its `encoder` parameter and uses `ps8622->bridge.encoder`, which depends on bridge core state already being set.
- `ps8622_set()` returns boolean-style failure instead of errno and only warns on I2C write failure.
- The configuration sequence is fixed to 6-bit VESA single-channel LVDS, which may not match all panels.
- Backlight update returns `-EINVAL` while disabled, so user-space brightness writes during suspend/off fail.
- Probe uses `i2c_client_get_device_id()` data for max lane count; OF-only matching must still provide a matching I2C ID path.

## Test/Build Signals
- Build with `CONFIG_DRM_PARADE_PS8622`, I2C, GPIO, regulator, backlight, DRM bridge, and panel bridge support.
- Probe tests should cover missing GPIOs, absent optional regulator, invalid high `lane-count`, internal vs external PWM, and panel bridge deferral.
- Runtime tests should validate power timing, full I2C config success, lane count programming, backlight brightness update only while enabled, and post-disable power/reset timing.
