# Research: sources/linux/drivers/gpu/drm/panel/panel-arm-versatile.c

## Purpose
Implements a DRM DPI panel driver for ARM Versatile reference boards, detecting attached TFT daughterboard panels from syscon registers and optionally controlling IB2 daughterboard display power.

## Important APIs/data structures
- `struct versatile_panel_type` describes each detectable panel: name, syscon magic value, fixed DRM mode, bus flags, physical size, and whether it can use IB2 control.
- `struct versatile_panel` stores device, DRM panel, selected panel type, parent syscon regmap, and optional IB2 regmap.
- `versatile_panels[]` contains Sanyo, Sharp, Epson, and Sanyo portrait panel descriptors.
- DRM panel callbacks implement enable, disable, and get-modes.

## Control flow
- Probe obtains the parent syscon regmap, allocates a DRM DPI panel, reads `SYS_CLCD`, masks panel ID bits, searches the descriptor table, and aborts with `-ENODEV` if no supported panel is detected.
- If the selected panel is IB2-capable, probe tries to find the IB2 syscon by compatible and records it when present.
- Enable/disable update IB2 control bits when an IB2 regmap is available.
- Get-modes duplicates the selected fixed mode and fills connector physical size and bus flags.

## Dependencies
Uses platform driver infrastructure, syscon/regmap, OF match data, videomode helper headers, and DRM panel/modes APIs. Kconfig depends on OF and `MFD_SYSCON` and selects `VIDEOMODE_HELPERS`.

## Integration points
Bound by compatible `arm,versatile-tft-panel`. The display controller receives a registered DPI panel whose mode is determined from board syscon hardware bits rather than DT mode timings.

## Risks
Unsupported or VGA/no-panel IDs return `-ENODEV`, which is expected but can look like probe failure. IB2 syscon lookup failure is silently treated as no IB2 control. Register definitions are board-family specific and assume the parent device node is the syscon provider.

## Test/build signals
Build with `CONFIG_DRM_PANEL_ARM_VERSATILE`. Runtime signals include syscon read success, log message naming the detected panel, correct mode dimensions, and IB2 register updates when using the IB2 daughterboard.
