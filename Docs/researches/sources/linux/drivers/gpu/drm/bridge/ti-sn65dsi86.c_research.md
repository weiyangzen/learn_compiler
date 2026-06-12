# Research: sources/linux/drivers/gpu/drm/bridge/ti-sn65dsi86.c

## Purpose
This driver supports the TI SN65DSI86 bridge, turning a MIPI DSI input into eDP or DisplayPort output. It is more than a simple DRM bridge: the top-level I2C device is split into auxiliary devices for the DRM bridge, DP AUX channel, optional GPIO controller, and optional PWM controller so panel, backlight, and HPD dependencies can probe independently.

## Important APIs/Data Structures
- `struct ti_sn65dsi86` is the central state object, carrying the I2C `regmap`, `drm_dp_aux`, `drm_bridge`, optional connector, MIPI DSI device, regulators, refclk, bridge lane mapping, HPD/comms mutexes, optional `gpio_chip`, and optional `pwm_chip` state.
- `ti_sn_bridge_funcs` exposes DRM bridge attach/detach, mode validation, EDID, detect, atomic pre-enable/enable/disable/post-disable, HPD, and debugfs callbacks.
- `ti_sn_aux_transfer()` implements native and I2C-over-AUX requests using the chip AUX registers and maps hardware timeout, short reply, and NACK status into DRM DP AUX semantics.
- `ti_sn_pwm_ops` and the GPIO callbacks expose backlight PWM and four GPIOs when their kernel options are reachable.
- `ti_sn65dsi86_init()` registers the I2C driver plus auxiliary `gpio`, `pwm`, `aux`, and `bridge` drivers.

## Control Flow
Probe validates I2C support, allocates bridge state, initializes regmap, enable GPIO, regulators, optional refclk, runtime PM, and reads the reversed device ID string. It then registers optional GPIO/PWM auxiliary devices and finally the AUX auxiliary device; AUX probe initializes `drm_dp_aux` and creates the bridge auxiliary device. Bridge probe resolves the downstream bridge on port 1, parses DP lane assignment/polarity, resolves the DSI host on port 0, sets eDP versus DisplayPort bridge type, registers the bridge, and attaches a synthetic MIPI DSI device. Atomic pre-enable powers the chip and enables comms when no refclk is present; atomic enable programs DSI rate, lane mapping, ASSR/scrambling, bpp, DP lane count, reads sink rates via AUX, trains the link, writes video timings, and enables the video stream. Disable paths turn off stream, link training, lane count, PLL, comms, and runtime PM references.

## Dependencies
The file depends on Linux I2C, regmap, regulator, GPIO, clk, runtime PM, auxiliary bus, PWM, debugfs, and DRM bridge/connector/MIPI DSI/DP AUX helpers. Device tree graph endpoints provide DSI host and DP/eDP output bridge; optional properties provide lane mapping, polarity, GPIO controller exposure, enable GPIO, supplies, refclk, and IRQ.

## Integration Points
It integrates into DRM bridge chains, DP AUX/DDC EDID reads, HPD notification through IRQ and `drm_kms_helper_hotplug_event()`, panel AUX child population, MIPI DSI host attachment, Linux GPIO consumers, and Linux PWM consumers. The top-level I2C device controls power and register access for all auxiliary subdevices, so runtime PM is the shared serialization boundary.

## Risks
Probe ordering is intentionally complex; regressions can strand panel or backlight devices in deferred probe. AUX transfers fail before comms are enabled on boards without a dedicated refclk, so EDID timing is fragile. Link training depends on sink DPCD reads and supported-rate matching. GPIO4 is shared with PWM and guarded by `pwm_pin_busy`; mistakes can produce conflicting pin ownership. Runtime PM reference leaks or missing references can power down the chip while GPIO, PWM, AUX, HPD, or bridge code still needs register access.

## Test/Build Signals
Build coverage requires `CONFIG_DRM`, I2C, auxiliary bus, regmap, regulator, MIPI DSI, and DP helper support; optional paths require `CONFIG_OF_GPIO` and reachable `CONFIG_PWM`. Runtime signals include successful device ID read, AUX registration, downstream bridge attach, DSI attach, EDID reads, HPD events, debugfs `status`, and successful link training without repeated `DP_PLL_LOCK` or training timeout errors.
