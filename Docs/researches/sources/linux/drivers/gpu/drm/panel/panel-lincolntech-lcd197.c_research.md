# Research: sources/linux/drivers/gpu/drm/panel/panel-lincolntech-lcd197.c

## Purpose
This driver supports the Lincoln Technologies LCD197 MIPI-DSI panel. It configures a 1080x1920 video-burst panel with explicit power, reset, and vendor command sequencing.

## Important APIs/data structures
`struct lincoln_lcd197_panel` embeds `drm_panel` and stores the DSI device, `"power"` regulator, enable GPIO, and reset GPIO. The main init sequence is directly encoded in `lincoln_lcd197_panel_prepare()` using `mipi_dsi_dcs_write_seq_multi()`. Panel callbacks live in `lincoln_lcd197_panel_funcs`.

## Control flow
`lincoln_lcd197_panel_probe()` configures four-lane RGB888 video burst DSI, allocates state, gets regulator/GPIO resources, attaches a DT backlight, adds the panel, and attaches the DSI device. `prepare()` enables power and GPIOs, toggles reset, writes the vendor register sequence, exits sleep, and waits 120 ms. `enable()` sends display-on; `disable()` sends display-off; `unprepare()` enters sleep, disables GPIOs, and powers down. `get_modes()` uses the fixed-mode helper.

## Dependencies
The file depends on DRM panel/probe helpers, MIPI DSI multi-context helpers, one regulator, two required GPIOs, and optional device-tree backlight.

## Integration points
It binds through `compatible = "lincolntech,lcd197"` as a `mipi_dsi_driver`. The connector receives physical dimensions and fixed timing from `lcd197_mode`.

## Risks
The large inline sequence is not descriptorized, so supporting variants would require code changes. `prepare()` manually cleans up on accumulated DSI errors, but regulator disable errors are not checked. The `reset_gpio` initial state and later active value must match board bindings; wrong polarity will break bring-up.

## Test/build signals
Signals include successful resource acquisition, DSI attach, no accumulated DSI errors in `prepare`, display-on/off callbacks working independently of power callbacks, correct 1080x1920 timing, backlight control, and repeated hot-unplug/remove paths without attached-host errors.
