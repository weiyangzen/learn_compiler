# Research: sources/linux/drivers/firmware/tegra/Makefile

## Purpose
This Makefile maps Tegra firmware Kconfig symbols and SoC selections to the objects that implement BPMP and IVC support.

## Important APIs and Data Structures
`tegra-bpmp-y` always includes `bpmp.o`. SoC-specific conditionals add `bpmp-tegra210.o` for Tegra210 and `bpmp-tegra186.o` for Tegra186, Tegra194, Tegra234, and Tegra264. `CONFIG_DEBUG_FS` adds `bpmp-debugfs.o`. Top-level object rules build `tegra-bpmp.o` for `CONFIG_TEGRA_BPMP` and `ivc.o` for `CONFIG_TEGRA_IVC`.

## Control Flow
There is no runtime flow. Kbuild collects the `tegra-bpmp-*` fragments into a composite object and links only the selected SoC/debugfs implementations.

## Dependencies
The file depends on Kconfig symbols from the Tegra architecture and firmware menu. Debugfs support is optional and only contributes the firmware debug mirror implementation when enabled.

## Integration Points
The composite `tegra-bpmp.o` supplies the core BPMP platform driver plus selected SoC transport operations. `ivc.o` supplies exported IVC ring-buffer helpers used by `bpmp-tegra186.c`.

## Risks
Missing a new Tegra SoC conditional here would leave the core BPMP driver without the matching transport ops. Multiple newer SoCs intentionally reuse `bpmp-tegra186.o`; changing that mapping affects shared BPMP transport behavior across several platforms.

## Test and Build Signals
Build matrix checks should verify that each enabled `CONFIG_ARCH_TEGRA_*_SOC` includes the expected transport object, that debugfs builds only with `CONFIG_DEBUG_FS`, and that `CONFIG_TEGRA_IVC` can build independently for the protocol library.
