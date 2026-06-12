# Research: sources/linux/drivers/net/wireless/ralink/Makefile

## Purpose
This Makefile connects the Ralink wireless vendor directory to the rt2x00 subdirectory build.

## Important APIs/data structures
- `obj-$(CONFIG_RT2X00) += rt2x00/` descends into the rt2x00 directory when rt2x00 support is built in or as a module.

## Control flow
Kbuild evaluates `CONFIG_RT2X00`. If it is `y` or `m`, Kbuild enters `rt2x00/` and uses that directory's Makefile to build selected libraries and drivers. If it is unset, no objects from this vendor subtree are built.

## Dependencies
The file depends on `CONFIG_RT2X00` from `ralink/rt2x00/Kconfig` and on the `rt2x00/Makefile` subdirectory.

## Integration points
- The parent wireless Makefile includes this vendor directory.
- `ralink/Kconfig` exposes the `CONFIG_RT2X00` symbol that controls this rule.
- The downstream rt2x00 Makefile maps individual symbols such as `CONFIG_RT2400PCI` and `CONFIG_RT2500PCI` to object files.

## Risks
- If `CONFIG_RT2X00` is not selected by any driver, the subdirectory is skipped even if lower-level object rules exist.
- A mismatch between Kconfig symbol names and this Makefile would silently prevent driver builds.

## Test/build signals
- Build with `CONFIG_RT2X00=y` or `m` should descend into `drivers/net/wireless/ralink/rt2x00/`.
- Build with all Ralink drivers disabled should skip the subtree.
- `make V=1` can confirm whether the subdirectory is entered.
