# Research: sources/linux/scripts/kconfig/nconf-cfg.sh

## Purpose
`nconf-cfg.sh` discovers host compiler and linker flags for the newer ncurses `nconfig` front end, which needs menu, panel, and ncurses libraries.

## Important APIs/Data Structures
- Positional arguments are cflags output path and libs output path.
- Preferred pkg-config package list is `menuw panelw ncursesw`; fallback is `menu panel ncurses`.
- It uses `HOSTPKG_CONFIG` when available and writes library order suitable for static linking.

## Control Flow
The script enables `set -eu`, tries pkg-config for wide-character libraries first, then regular libraries. If pkg-config cannot satisfy the request, it checks common include paths for ncursesw and ncurses, then a direct `/usr/include/ncurses.h` fallback. On success it writes include flags and `-lmenu* -lpanel* -lncurses*` in order. On failure it prints package-install guidance and exits nonzero.

## Dependencies
It depends on POSIX shell, optional pkg-config, host ncurses/menu/panel development headers and libraries, and writable output paths.

## Integration Points
Kbuild invokes this script before compiling/linking `nconf`. Its generated cflags/libs are consumed by host-tool make rules. It is parallel in role to `mconf-cfg.sh` but includes panel/menu libraries required by nconfig.

## Risks
Static linking is sensitive to library order, which the script deliberately preserves. Host installations without pkg-config may still be missed if headers live outside checked directories. The script does not perform a final compiler probe, unlike `mconf-cfg.sh`.

## Test/Build Signals
`make nconfig` should build with wide-character ncurses when available, regular ncurses as fallback, and clear diagnostics when dependencies are absent. Static host compiler setups should verify the emitted library order.
