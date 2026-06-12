# Research: sources/linux/scripts/kconfig/mconf-cfg.sh

## Purpose
`mconf-cfg.sh` discovers host compiler and linker flags for the ncurses-based `menuconfig` front end and writes them to build-system-provided output files.

## Important APIs/Data Structures
- Positional arguments are cflags output path and libs output path.
- It prefers `ncursesw`, falls back to `ncurses`, then checks common include paths, and finally probes the host compiler.
- It uses `HOSTPKG_CONFIG` and `HOSTCC` from the environment.

## Control Flow
The script first tries pkg-config for wide-character ncurses and regular ncurses. If pkg-config is absent or unusable, it checks `/usr/include/ncursesw/ncurses.h` and `/usr/include/ncurses/ncurses.h`. As a final probe, it pipes an include test into `${HOSTCC} -E`. On success it writes cflags/libs and exits; otherwise it emits installation guidance and exits nonzero.

## Dependencies
It depends on POSIX shell, optional pkg-config, host ncurses development headers/libraries, and a functioning host C compiler.

## Integration Points
Kbuild invokes it before compiling `mconf.c` and `lxdialog` sources. Its outputs feed host-tool compilation and linking.

## Risks
Library and include path probing is host-specific. Static or cross-host toolchains may need pkg-config to return the right flags. The fallback compiler probe only verifies headers, while linker flags are assumed as `-lncurses`.

## Test/Build Signals
`make menuconfig` should build using `ncursesw` when available and fall back cleanly otherwise. Missing dependencies should produce the scripted diagnostic rather than obscure compile errors.
