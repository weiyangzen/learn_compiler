# Research: sources/linux/drivers/video/backlight/da903x_bl.c

## Purpose
`da903x_bl.c` exposes the DA9030 and DA9034 PMIC WLED outputs as backlight devices. It maps backlight brightness to PMIC current/trim registers and toggles the boost/charge-pump enable bits around zero brightness.

## Important APIs/Data Structures
`struct da903x_backlight_data` keeps the parent PMIC device, WLED device ID, and cached brightness. `da903x_backlight_ops` implement suspend/resume-aware `update_status` and `get_brightness`. DA9030 uses `DA9030_WLED_CONTROL`, while DA9034 uses `DA9034_WLED_CONTROL1/2` and optional `da9034_backlight_pdata` output-current setup.

## Control Flow
Probe validates `pdev->id`, chooses a max brightness of 7 for DA9030 or 127 for DA9034, optionally programs output current, registers the backlight, initializes brightness to max, and calls `backlight_update_status()`. Updates write the brightness register and enable or disable boost hardware when crossing zero.

## Dependencies
It depends on the DA903x MFD helpers (`da903x_write`, `da903x_update`, `da903x_set_bits`, `da903x_clr_bits`), platform devices, and the backlight subsystem.

## Integration Points
The parent MFD creates platform children with IDs `DA9030_ID_WLED` or `DA9034_ID_WLED`. Userspace interacts through the raw backlight class.

## Risks
The driver caches brightness rather than reading hardware on `get_brightness`. DA9034 output-current platform data is written without checking the return value. Invalid platform IDs fail probe.

## Test/Build Signals
Build requires DA903x MFD headers. Runtime signals include correct platform ID matching, successful backlight registration, and register writes when brightness is set to zero and nonzero.
