# Research: sources/linux/arch/arm64/boot/dts/marvell/mmp/Makefile

## Purpose
This Makefile registers the Marvell MMP ARM64 device tree for the `pxa1908-samsung-coreprimevelte` platform. It is a narrow child manifest consumed from the parent Marvell DTS Makefile.

## Important APIs/data structures
The file contains one Kbuild registration:

- `dtb-$(CONFIG_ARCH_MMP) += pxa1908-samsung-coreprimevelte.dtb`

There are no helper variables, subdirectories, overlays, or custom flags.

## Control flow
The file is declarative:

1. If `CONFIG_ARCH_MMP` is enabled, the single DTB target is appended to the build list.
2. The parent Marvell Makefile reaches this file through `subdir-y += mmp`.

## Dependencies
- Kbuild `dtb-*` semantics.
- `CONFIG_ARCH_MMP`.
- The parent `sources/linux/arch/arm64/boot/dts/marvell/Makefile` including the `mmp` subdirectory.
- The matching `pxa1908-samsung-coreprimevelte.dts` source.

## Integration points
- Child of the Marvell ARM64 DTS subtree.
- Supplies one concrete output into the standard `dtbs` build path.
- Separates MMP-specific board enumeration from the main MVEBU-focused parent file.

## Risks
- Because there is only one target, the main failure mode is a stale filename or missing DTS source.
- Splitting the target into a subdirectory can make it easy to overlook when auditing all Marvell DT outputs.

## Test/build signals
- Enabling `CONFIG_ARCH_MMP` and running a DT build is sufficient to validate the manifest.
- The file is so small that syntax risk is negligible; existence and correctness of the referenced DTS is the real signal.
