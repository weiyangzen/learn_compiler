# Research: sources/linux/drivers/gpu/drm/panel/panel-raspberrypi-touchscreen.c

## Purpose
This driver supports the Raspberry Pi 7-inch touchscreen assembly, which combines a DPI LCD, Toshiba TC358762 DSI-to-DPI bridge, and an I2C ATTINY controller for power/backlight/setup. It presents a DRM DSI panel while coordinating both an I2C driver and an internal DSI driver.

## Important APIs/Data Structures
`enum REG_ADDR` names ATTINY I2C registers for ID, GPIO, power, PWM, and bridge indirect writes. Numerous `#define` values name TC358762 bridge registers. `struct rpi_touchscreen` stores the DRM panel, registered DSI device, and I2C client. `rpi_touchscreen_i2c_read/write` access ATTINY registers, while `rpi_touchscreen_write` sends bridge register writes through DSI generic packets.

## Control Flow
I2C probe allocates a DSI connector panel, validates ATTINY firmware revision, powers the panel off, finds the remote DSI host through OF graph, registers a synthetic MIPI DSI device, and adds the panel. The DSI subdriver probe configures one lane RGB888 sync-pulse video mode and attaches to the host. Prepare powers on through I2C, polls a port bit, programs bridge lane/PPI/LCD/system registers over DSI, and starts PPI/DSI. Enable sets PWM to full and applies the default horizontal flip bit. Disable clears PWM and powers off. Remove detaches/unregisters the DSI device and removes the panel.

## Dependencies
The file depends on I2C SMBus, OF graph helpers, MIPI DSI device registration/attach APIs, DRM panel/mode APIs, media bus formats, and module init/exit registration of both DSI and I2C drivers.

## Integration Points
The OF compatible is `raspberrypi,7inch-touchscreen-panel`. The I2C node must have a graph endpoint to a probed DSI host. The synthetic DSI device type is `rpi-ts-dsi`, matched by the internal DSI driver. The connector advertises an 800x480 mode and RGB888 1x24 bus format.

## Risks
The prepare polling loop lacks a sleep and does not fail if the power-good bit never appears. `rpi_touchscreen_write` ignores the return value from `mipi_dsi_generic_write`. Probe ordering is sensitive: missing DSI host causes `-EPROBE_DEFER`, while malformed graph endpoints fail probe. The driver hard-codes full backlight PWM and default orientation bit.

## Test/Build Signals
Build requires I2C, OF graph, MIPI DSI, and DRM panel support. Runtime signals include accepted ATTINY revision (`0xde` or `0xc3`), successful synthetic DSI registration and attach, bridge register writes during prepare, one preferred 800x480 mode, and PWM/power I2C writes during enable/disable.
