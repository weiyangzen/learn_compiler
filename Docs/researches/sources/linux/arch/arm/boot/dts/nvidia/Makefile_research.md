# Research: sources/linux/arch/arm/boot/dts/nvidia/Makefile

## Purpose
Lists the DTB targets for multiple generations of NVIDIA Tegra ARM SoCs and boards.

## Important APIs/Data Structures
Uses grouped `dtb-$(CONFIG_ARCH_TEGRA_...)` assignments for Tegra20, Tegra30, Tegra114, and Tegra124 platform families. Each block enumerates the supported board or product variants for that SoC generation.

## Control Flow
Each Tegra generation is gated by its own architecture symbol, allowing Kbuild to build only the DTBs relevant to the configured SoC family.

## Dependencies
Depends on the corresponding Tegra DTS sources and the standard ARM DTC rules.

## Integration Points
This file is the NVIDIA Tegra board manifest under the ARM DTS tree. It exposes both reference boards and shipping products such as tablets, development kits, and modules to the common DTB build.

## Risks
Per-generation grouping helps readability, but the file still relies on explicit board enumeration. Missing additions or stale product filenames can reduce board coverage without any structural warning.

## Test/Build Signals
A successful Tegra-enabled DTB build emits the listed `tegra*` artifacts for the selected generations. DTC errors or missing source files are the typical failure modes.
