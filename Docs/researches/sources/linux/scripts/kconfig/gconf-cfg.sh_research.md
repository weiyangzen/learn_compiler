# Research: sources/linux/scripts/kconfig/gconf-cfg.sh

## Purpose
`gconf-cfg.sh` discovers the host compiler/linker flags needed to build the GTK-based `gconfig` front end. It writes one cflags file and one libs file for the build system.

## Important APIs/Data Structures
- Inputs are positional: output path for cflags, then output path for libs.
- It uses `HOSTPKG_CONFIG` from the environment to query `gtk+-3.0`.
- Output files contain the result of `${HOSTPKG_CONFIG} --cflags gtk+-3.0` and `--libs gtk+-3.0`.

## Control Flow
The script enables `set -eu`, validates that `HOSTPKG_CONFIG` is executable, checks that the GTK package exists, prints human-oriented diagnostics on failure, and writes cflags/libs on success.

## Dependencies
It depends on a pkg-config-compatible tool and the GTK 3 development package. It uses only POSIX shell features and simple redirection.

## Integration Points
The Kbuild host-tool build invokes this script before compiling `gconf.c`. Generated files are consumed by the make rules that build the GTK front end.

## Risks
The script assumes `HOSTPKG_CONFIG` is set and command-discoverable. Missing GTK development headers or wrong host pkg-config path fail the `gconfig` build early. Since output paths are overwritten directly, callers must provide paths in writable build directories.

## Test/Build Signals
`make gconfig` should either produce cflags/libs and compile `gconf.c`, or emit the expected missing-pkg-config/missing-GTK diagnostic. A cross-build host-tools setup should verify that `HOSTPKG_CONFIG`, not target pkg-config, is used.
