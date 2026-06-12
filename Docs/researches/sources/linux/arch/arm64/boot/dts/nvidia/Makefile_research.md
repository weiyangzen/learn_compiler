# Research: sources/linux/arch/arm64/boot/dts/nvidia/Makefile

## Purpose
This Makefile is the NVIDIA Tegra DTB manifest for arm64. It selects which board images are built across Tegra132, 210, 186, 194, 234, and 264 generations.

## Important APIs/data structures
Two kbuild mechanisms matter here. `dtb-$(CONFIG_ARCH_TEGRA_*_SOC) += ...` lists the board outputs, while per-target `DTC_FLAGS_<base> := -@` enables symbol generation for boards that support device-tree overlays.

## Control flow
There is no script logic. Kbuild evaluates the active SoC config, enables symbol-rich `dtc` invocations where requested, and emits the named DTBs.

## Dependencies
It depends on the Tegra architecture config symbols, the board DTS files, and the kernel dtc integration that understands target-specific `DTC_FLAGS_*`.

## Integration points
The file integrates Tegra board descriptions into `make dtbs`, especially Jetson-style platforms where overlay-capable base DTBs need `-@`.

## Risks
Incorrect `DTC_FLAGS_*` values can quietly break overlay workflows even if the base DTB still compiles. Another risk is board churn across Tegra generations: a renamed composite board string like `p3509-0000+p3668-0001` must stay aligned with file names and downstream flashing tools.

## Test/build signals
Successful builds under the matching Tegra configs are the basic signal. Overlay-capable outputs should also contain symbols, which is why the `-@` lines are significant even though they do not change the filename list.
