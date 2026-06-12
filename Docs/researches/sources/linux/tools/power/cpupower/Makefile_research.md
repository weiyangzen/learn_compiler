# Research: sources/linux/tools/power/cpupower/Makefile

## Purpose

The cpupower Makefile builds libcpupower, the `cpupower` command, translations, optional `cpufreq-bench`, installation artifacts, and cleanup/uninstall targets.

## Important APIs and Data Structures

Key variables include `OUTPUT`, `DEBUG`, `V`, `NLS`, `CPUFREQ_BENCH`, `STATIC`, `VERSION`, `LIB_VER`, install directories, toolchain variables, `UTIL_OBJS`, `LIB_OBJS`, `LIB_HEADERS`, and gettext file lists. Major targets are `all`, `libcpupower`, `create-gmo`, `compile-bench`, `install-*`, `install`, `uninstall`, `clean`, and `help`.

## Control Flow

The build validates the output directory, configures compiler/linker flags, compiles shared library objects, links either `libcpupower.so` symlinks or a static archive, compiles utility objects, links `cpupower`, optionally generates translations and bench, and installs binaries, headers, systemd service, completion, config, docs, and man pages.

## Dependencies

It depends on gcc/binutils, optional gettext tools, optional bench submake, libpci and librt for the command, and repository utils/helpers and lib sources.

## Integration Points

This is the central build contract for distributions and developers consuming cpupower tools and libcpupower.

## Risks

Installation and uninstall paths must match packaging expectations; the uninstall target contains a path for `${bindir}/utils/cpupower` that should be reviewed against install. `STATIC=true`, `O=`, NLS, and systemd options change artifact sets.

## Test and Build Signals

Signals include `make`, `make STATIC=true`, `make O=<dir>`, `make install DESTDIR=<pkgroot>`, shared-library symlink correctness, generated `.gmo` files when gettext exists, and bench compilation when enabled.
