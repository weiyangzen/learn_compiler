# Research: sources/linux/include/dt-bindings/memory/tegra30-mc.h

## Purpose
Defines Tegra30 memory-controller binding IDs for software groups, memory-controller reset lines, and memory clients.

## Important APIs/Data Structures
The public surface is the `TEGRA_SWGROUP_*` group IDs, `TEGRA30_MC_RESET_*` reset identifiers, and `TEGRA30_MC_*` memory-client numbers for read and write clients such as display, HDA, host1x, SATA, VDE, VI, and CPU groups.

## Control Flow
The file has no runtime branches. Device-tree cells expand these macros, and the Tegra30 memory-controller driver maps the integer IDs to register bits or memory-client metadata.

## Dependencies
It is self-contained and depends semantically on the Tegra30 MC register layout and the Linux Tegra memory-controller binding.

## Integration Points
Used by Tegra30 DTS files, memory-controller reset consumers, SMMU/SWGROUP configuration, and MC fault reporting paths.

## Risks
The reset, SWGROUP, and memory-client namespaces are separate but all use small integers, so copying a value into the wrong property can compile while configuring the wrong hardware path. Existing values should remain stable for DT ABI compatibility.

## Test/Build Signals
Signals include successful DT compilation, reset-controller consumer lookup, correct MC client naming in faults, and no regressions in Tegra30 display, media, storage, or host1x clients that depend on these IDs.
