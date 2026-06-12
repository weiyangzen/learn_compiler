# Research: sources/linux/drivers/gpu/drm/panel/panel-auo-a030jtn01.c

## Purpose
Implements a SPI/DPI DRM panel driver for the AU Optronics A030JTN01.0 320x480 TFT LCD panel.

## Important APIs/data structures
- Register macros cover standby, vertical blank, and horizontal blank fields.
- `struct a030jtn01_info` stores modes, size, bus format, and bus flags.
- `struct a030jtn01` stores the DRM panel, SPI device, regmap, descriptor, power regulator, and reset GPIO.
- `a030jtn01_regmap_config` defines 8-bit register/value access, a read flag, and readable/writeable register filtering.

## Control flow
- Probe forces SPI mode 3 and 3-wire mode, allocates a DRM DPI panel, creates the SPI regmap, gets match data, power regulator, reset GPIO, optional backlight, and registers the panel.
- Prepare enables power, toggles reset, performs a required dummy read, writes vertical and horizontal back-porch register fields, and handles errors by asserting reset and disabling power.
- Enable sets standby bit and optionally waits for image stability before backlight; disable clears standby.
- Get-modes duplicates fixed 50 Hz and 60 Hz modes and fills RGB888 delta bus format and negative-edge bus flag.

## Dependencies
Uses SPI, regmap, bitfield helpers, regulator, GPIO, delay, module/device matching, media bus formats, and DRM panel/modes APIs.

## Integration points
Bound by SPI ID `a030jtn01` and OF compatible `auo,a030jtn01`. Display controllers consume it as a DPI panel with advertised media bus format and timing modes.

## Risks
The dummy register read is required for correct colors but undocumented, making regressions hard to diagnose. The readable/writeable mask must match hardware exactly. Enable/disable standby control returns only the regmap operation result; downstream image stability still depends on external timing.

## Test/build signals
Build with `CONFIG_DRM_PANEL_AUO_A030JTN01`. Runtime signals include successful 3-wire SPI regmap transactions, correct colors after dummy read, advertised 50/60 Hz modes, and stable standby/power transitions.
