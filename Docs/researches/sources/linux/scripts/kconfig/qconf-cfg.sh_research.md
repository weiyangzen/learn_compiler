# Research: sources/linux/scripts/kconfig/qconf-cfg.sh

## Purpose
`qconf-cfg.sh` discovers host Qt build flags needed for the graphical `xconfig` frontend.

## Important APIs/Data Structures
The script accepts output paths for cflags, libs, and Qt host binary directory. It uses `${HOSTPKG_CONFIG}` to test `Qt6Core Qt6Gui Qt6Widgets` first, then `Qt5Core Qt5Gui Qt5Widgets`.

## Control Flow
After `set -eu`, it verifies that the pkg-config command exists. If Qt6 packages are present, it writes Qt6 cflags, appends `-std=c++17`, writes libs, writes Qt6 `libexecdir`, and exits. Otherwise it tries Qt5, writing Qt5 cflags, libs, and `host_bins`. If neither exists, it prints an install hint and exits with failure.

## Dependencies
It depends on a working host pkg-config command and installed Qt5 or Qt6 development packages.

## Integration Points
Kbuild invokes this helper while preparing `qconf` build variables. The generated files feed compilation/linking of `qconf.cc` and Qt moc tooling.

## Risks
Wrong `HOSTPKG_CONFIG` or `PKG_CONFIG_PATH` yields a hard failure. Qt6 requires C++17, so omitting the appended flag would break newer builds.

## Test/Build Signals
`make xconfig` is the primary integration signal. Presence of generated cflags/libs/bin files confirms discovery succeeded.
