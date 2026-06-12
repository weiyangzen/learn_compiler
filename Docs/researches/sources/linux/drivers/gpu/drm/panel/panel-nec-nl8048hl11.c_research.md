# Research: sources/linux/drivers/gpu/drm/panel/panel-nec-nl8048hl11.c

## Purpose
This is a SPI-configured DPI DRM panel driver for the NEC NL8048HL11. It initializes the panel controller over SPI, uses a reset GPIO as panel enable, and reports an 800x480 timing.

## Important APIs/data structures
`struct nl8048_panel` embeds `drm_panel`, stores the SPI device and reset GPIO. `nl8048_write()` emits the panel-specific four-byte SPI command format. `nl8048_init()` writes the controller register table and finalizes register 2. `nl8048_pm_ops` provides suspend/resume hooks.

## Control flow
`nl8048_probe()` allocates a DPI panel, requests reset GPIO low, configures SPI mode 0 and 32-bit words, runs `spi_setup()`, initializes the panel, and adds it. `enable()` raises reset; `disable()` lowers it. Suspend writes register 2 to `0x01` and waits. Resume redoes SPI setup, clears register 2, and reruns init. `get_modes()` duplicates the 800x480 mode and sets bus flags.

## Dependencies
The driver depends on SPI, GPIO consumer APIs, Linux PM helpers, and DRM panel/mode helpers. It does not manage regulators or a DRM backlight.

## Integration points
It binds via `compatible = "nec,nl8048hl11"` or SPI ID `nl8048hl11`. The connector type is DPI, so display pixel transport is external to the SPI command channel.

## Risks
SPI word size and the four-byte command order are panel-specific; controller misconfiguration can be silent. Suspend/resume ignores write errors, which could leave the panel in a mismatched state. The reset GPIO acts as enable, so naming or polarity mistakes are high-impact.

## Test/build signals
Signals include successful SPI setup at 32 bits per word, init table writes, 800x480 mode publication, bus flags matching hardware sampling, reset GPIO toggling, and suspend/resume restoring the visible display.
