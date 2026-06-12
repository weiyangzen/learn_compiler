# Research: sources/linux/arch/arm/boot/dts/actions/Makefile

## Purpose
Enumerates the Device Tree blobs built for Actions Semi ARM platforms.

## Important APIs/Data Structures
The key build structure is `dtb-$(CONFIG_ARCH_ACTIONS)`, which appends five Actions-based board DTBs when the matching architecture option is enabled.

## Control Flow
Kbuild evaluates the `dtb-$(CONFIG_ARCH_ACTIONS)` variable expansion; if the config symbol resolves truthy, the listed DTBs become build targets, otherwise they are ignored.

## Dependencies
Depends on `CONFIG_ARCH_ACTIONS` and on the corresponding `.dts` source files existing in the same DTS subtree. It relies entirely on generic Kbuild/DTC rules for actual compilation.

## Integration Points
This makefile plugs the Actions platform family into the ARM `make dtbs` flow via the parent DTS manifest. Each listed board DTB becomes available to packaging, firmware, or kernel-install workflows once selected.

## Risks
The file is a pure manifest, so the main risks are stale board lists or DTB names that no longer match source filenames. Missing entries mean boards never get built or tested in regular DTB sweeps.

## Test/Build Signals
The build signal is the presence or absence of the five listed `owl-*` DTB outputs when `CONFIG_ARCH_ACTIONS` is enabled. Name mismatches surface as missing-file build errors from DTC/Kbuild.
