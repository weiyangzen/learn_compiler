# Research: sources/linux/drivers/gpu/drm/panel/panel-sony-acx565akm.c

## Purpose
This file implements a SPI-controlled DPI DRM panel driver for Sony ACX565AKM-family LCD modules. It includes detection of multiple MIPI DBI-like display IDs, panel enable/disable sequencing, raw backlight control, and optional CABC sysfs controls.

## Important APIs/data structures
`struct acx565akm_panel` stores the DRM panel, SPI device, reset GPIO, backlight, mutex, model/revision metadata, feature booleans for brightness control and CABC, enabled state, CABC mode, and sleep-command guard timing. `acx565akm_transfer()` is the common SPI transaction helper for 9-bit commands, writes, and reads. Backlight operations are in `acx565akm_bl_ops`; CABC sysfs attributes are `cabc_mode` and `cabc_available_modes`.

## Control flow
Probe allocates the panel, sets SPI mode 3, initializes the mutex, gets reset GPIO, detects the panel by reading display status and ID, initializes backlight/CABC when supported, and adds the panel. Detection maps display ID values to ACX565AKM, L4F00311, LPH8923, or LS041Y3. `enable()` locks, runs `acx565akm_power_on()`, exits sleep with a 120 ms guard, enables display, restores CABC mode, and updates backlight. `disable()` locks and powers off by display-off, sleep-in, delay, reset assert, and another delay. `get_modes()` advertises a fixed 800x480 DPI mode and bus flags.

## Dependencies
The driver depends on SPI, GPIO, mutexes, jiffies/scheduler timeout, backlight, DRM panel/modes, DRM connector bus flags, and MIPI DCS command definitions.

## Integration points
The driver is registered as a SPI driver with OF compatible `sony,acx565akm` and SPI ID `acx565akm`. DRM sees a DPI panel. Backlight is registered directly with `backlight_device_register()` rather than devm helpers, and optional CABC controls are attached under the backlight device.

## Risks
The file itself notes TODOs around backlight lifecycle and prepare/unprepare separation. The SPI transfer helper logs errors but does not return them to many callers, so command failures can be hidden. Sleep in/out timing uses jiffies guard logic and assumes valid PCLK/HS/VS timing from the host during transitions. Detection can leave reset deasserted when bootloader already enabled the panel. CABC and backlight sysfs paths rely on mutex discipline but still perform direct hardware reads/writes.

## Test/build signals
Build requires SPI, backlight, and DRM panel support. Runtime validation should confirm display ID detection, mode advertisement, bus flags, CABC sysfs behavior on ACX565AKM, backlight brightness get/set, sleep guard timing, and clean remove unregistering the backlight and CABC group.
