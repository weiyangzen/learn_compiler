# Research: sources/linux/scripts/package/buildtar

## Purpose
`buildtar` assembles a temporary directory containing kernel files, modules, optional DTBs, and architecture-specific boot images for tarball packaging.

## Important APIs/Data Structures
It accepts one positional temporary directory. It uses `ARCH`, `SRCARCH`, `KERNELRELEASE`, `KBUILD_IMAGE`, `objtree`, `srctree`, `KCONFIG_CONFIG`, and `MAKE`.

## Control Flow
The script recreates the temp directory, optionally installs DTBs, installs modules, copies `System.map`, config, and `vmlinux`, then chooses an architecture-specific installed image path through a case statement.

## Dependencies
It depends on Kbuild `modules_install` and `dtbs_install`, plus built kernel image files in architecture-specific locations.

## Integration Points
It is used by kernel package targets that produce tar archives rather than distro-native packages.

## Risks
Comments note MIPS and arm64 can pick stale image files because they scan for the first existing file. Missing architecture image paths fail under `set -e`.

## Test/Build Signals
A successful run leaves the temp directory populated under `boot/` and module directories, ready for archiving.
