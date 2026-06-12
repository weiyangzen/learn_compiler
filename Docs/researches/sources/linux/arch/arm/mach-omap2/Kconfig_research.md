# Research: sources/linux/arch/arm/mach-omap2/Kconfig

## Purpose
Defines Kconfig options for the OMAP2+ family, including SoC-family selection, common architectural capabilities, board selection, and optional power-management features used by the listed mach-omap2 sources.

## Important APIs/data structures
- Top-level SoC symbols such as `ARCH_OMAP2`, `ARCH_OMAP3`, `ARCH_OMAP4`, `SOC_AM33XX`, `SOC_AM43XX`, `SOC_OMAP5`, and `SOC_DRA7XX`.
- Shared umbrella symbols like `ARCH_OMAP2PLUS`, `OMAP_HWMOD`, `SOC_HAS_OMAP2_SDRC`, and `SOC_HAS_REALTIME_COUNTER`.
- Optional PM-related options including `POWER_AVS_OMAP`, `POWER_AVS_OMAP_CLASS3`, and `OMAP3_L2_AUX_SECURE_SAVE_RESTORE`.
- Board symbols `MACH_OMAP_GENERIC`, `MACH_NOKIA_N8X0`, and related Nokia suboptions.

## Control flow
Kconfig drives build-time control flow rather than runtime flow. Selecting an SoC family pulls in prerequisite subsystems and indirectly determines which files from `Makefile` are compiled, which machine descriptors are active, and which PM/clockdomain implementations are reachable.

## Dependencies
Depends on ARM multi-platform architecture options and many generic kernel subsystems. It also creates the config symbols consumed throughout `Makefile`, `board-generic.c`, `board-n8x0.c`, PM/restart code, and clockdomain data files.

## Integration points
Acts as the top-level contract tying mach-omap2 code into the kernel configuration system. The listed source files are compiled or feature-gated based on symbols declared here.

## Risks
Because many symbols `select` substantial subsystems, incorrect Kconfig relationships can cause hidden build or runtime assumptions. Board and SoC defaults are broad, so legacy platform-data code can be pulled in alongside DT-based paths if dependencies are not carefully managed.

## Test/build signals
The strongest signals are Kconfig visibility and whether the expected objects appear in the build based on selected symbols. Runtime evidence comes indirectly from which machine descriptions and drivers are present in the resulting kernel.
