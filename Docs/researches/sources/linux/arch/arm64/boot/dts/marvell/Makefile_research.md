# Research: sources/linux/arch/arm64/boot/dts/marvell/Makefile

## Purpose
This Makefile defines the Marvell ARM64 DTB build manifest, primarily for the MVEBU SoC family, and delegates additional DT handling to the `mmp` subdirectory. It is both a target list and a subtree integration point.

## Important APIs/data structures
The file contains:

- 34 `dtb-$(CONFIG_ARCH_MVEBU) += ...` entries covering Armada 3720/7040/8040/8080, CN9130/9131/9132, AC5, and ClearFog-related boards.
- One `subdir-y += mmp` directive.

The DTB list mixes evaluation boards, carrier boards, commercial boards, and board revisions such as `-B`, `-A`, `-v7`, or `-emmc`.

## Control flow
Kbuild interpretation is:

1. If `CONFIG_ARCH_MVEBU` is enabled, all listed Marvell MVEBU DTBs are appended to the DT target set.
2. Independently, `subdir-y += mmp` descends into the `mmp` directory so its own Makefile can contribute additional targets.

This makes the file both a leaf manifest for MVEBU and a parent aggregator for another Marvell-related architecture slice.

## Dependencies
- Kbuild `dtb-*` and `subdir-y` behavior.
- `CONFIG_ARCH_MVEBU` for the explicit DTB list.
- The `mmp` child directory and its Makefile.
- Corresponding DTS sources for every listed board.

## Integration points
- Parent ARM64 DTS Makefiles include this vendor Makefile.
- The `mmp` subdirectory integration broadens Marvell coverage beyond the local MVEBU entries.
- Standard DT build targets such as `make dtbs` depend on the registrations here to discover Marvell outputs.

## Risks
- The long flat list is susceptible to stale board names and accidental duplication.
- `subdir-y` means build coverage is split across files; maintainers must inspect both this file and `mmp/Makefile` to understand the full Marvell output set.
- Revision-suffixed board names can be easy to mis-sort or update inconsistently.

## Test/build signals
- A DT build with `CONFIG_ARCH_MVEBU=y` is the direct verification path for the explicit targets.
- The presence of `subdir-y += mmp` means complete validation also requires the child subtree to resolve successfully.
- The `# Mvebu SoC Family` comment is the only local structural documentation.
