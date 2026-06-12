# Research: sources/linux/include/ufs/ufs_quirks.h

## Purpose
This header defines device/vendor quirk matching data and quirk bits used by the UFS core to work around known device behavior.

## Important APIs/Data Structures
`ufs_dev_quirk` matches `wmanufacturerid`, model prefix/string, and quirk bitmask. Vendor IDs include Micron, Samsung, SK hynix, Toshiba, and WDC. Quirk bits cover DL NAC recovery, PA_TACTIVATE handling, low-power delays, host PA timing, SaveConfigTime, debug save config, extended-feature probing, hibern8 timing, and timestamp absence.

## Control Flow
During device initialization the host driver matches discovered manufacturer/model against a quirk table, sets quirk bits, and later conditionally adjusts link timing, recovery, feature detection, and timestamp use.

## Dependencies
It expects string helpers such as `strncmp`/`strlen` where used and UFS device identification from `ufs.h`/driver code.

## Integration Points
It integrates with `ufshcd_fixup_dev_quirks()`, UFS error recovery, power management, link configuration, and feature probing paths.

## Risks
Overbroad model prefix matching can apply workarounds to unaffected devices. Missing quirks can produce timeouts, link instability, or noisy recovery behavior.

## Test/Build Signals
Signals include matching expected quirk bits during probe logs, stable hibern8 entry/exit, successful gear switching, and absence of repeated timeout/recovery on affected devices.
