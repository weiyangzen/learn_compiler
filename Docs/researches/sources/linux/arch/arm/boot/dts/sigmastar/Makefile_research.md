# Research: sources/linux/arch/arm/boot/dts/sigmastar/Makefile

## Purpose
This makefile defines the ARM DTB outputs for SigmaStar/MStarV7 boards in this subtree. It is the build manifest for supported Infinity and Mercury family boards.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_MSTARV7) += ...` with a concise list of board DTBs. The target names encode the SigmaStar SoC variant and specific board identity.

## Control Flow
When `CONFIG_ARCH_MSTARV7` is enabled, all listed DTS sources are compiled into DTBs. No subdirectory expansion or overlay-specific logic is present.

## Dependencies
It depends on the corresponding DTS files and the MStarV7 architecture configuration. Shared SigmaStar include files are transitive dependencies outside the makefile.

## Integration Points
This fragment plugs into the standard ARM device-tree build and communicates which SigmaStar boards are meant to be supported upstream. It is also the update point when new board DTS files land.

## Risks
Small platform lists can still drift if maintainers add DTS files without updating the manifest. Since these boards are relatively niche, regressions may survive longer if CI does not compile them regularly.

## Test/Build Signals
The build signal is successful DTB generation with `CONFIG_ARCH_MSTARV7=y`. Board booting remains the needed runtime signal for validating clocks, memory, and peripheral nodes.
