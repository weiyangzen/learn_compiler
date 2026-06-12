# Research: sources/linux/drivers/gnss/Makefile

## Purpose
- Maps GNSS Kconfig symbols to kbuild objects.
- Builds the GNSS core and optional serial, vendor serial, and USB driver modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_GNSS) += gnss.o` with `gnss-y := core.o` creates the core.
- `gnss-serial-y`, `gnss-mtk-y`, `gnss-sirf-y`, `gnss-ubx-y`, and `gnss-usb-y` define one-source composite objects.

## Control Flow
- kbuild includes each object only when the matching Kconfig symbol is enabled.
- Runtime initialization is in the corresponding source files.

## Dependencies
- Depends on Kconfig for valid symbol combinations.
- Assumes serial vendor objects can link against the core and optional `gnss-serial` helper as configured.

## Integration Points
- Establishes module names used by documentation and users.
- Connects transport layers and vendor power-management glue to the common GNSS core.

## Risks
- Object list drift would break module generation after source renames or splits.
- A driver using helper symbols without the matching `obj-*` selection would fail at link time.

## Test/Build Signals
- Successful builds for `CONFIG_GNSS=m` and each optional driver as built-in or module are the primary signals.
- Expected modules include `gnss`, `gnss-serial`, `gnss-mtk`, `gnss-sirf`, `gnss-ubx`, and `gnss-usb`.
