# Research: sources/linux/arch/arm64/boot/dts/sprd/Makefile

## Purpose
This Makefile enumerates Spreadtrum/Unisoc arm64 DTBs for the boot DTS build.

## Important APIs/data structures
It uses one `dtb-$(CONFIG_ARCH_SPRD) += ...` multiline list to map the Spreadtrum architecture symbol to several phone and platform DTB outputs.

## Control flow
Kbuild appends the listed files if `CONFIG_ARCH_SPRD` is set and invokes `dtc` to build them.

## Dependencies
It depends on `CONFIG_ARCH_SPRD`, the named DTS sources, and the generic arm64 dts make hierarchy.

## Integration points
It ties the SPRD DTS subtree into regular kernel artifact generation.

## Risks
As with other manifest files, the main risk is mismatch between source filenames and the declared output list, especially as SoC naming evolves.

## Test/build signals
The listed `sc9836`, `sp9860g`, `sp9863a`, `ums512`, and `ums9620` DTBs should all appear in a successful SPRD-enabled `dtbs` build.
