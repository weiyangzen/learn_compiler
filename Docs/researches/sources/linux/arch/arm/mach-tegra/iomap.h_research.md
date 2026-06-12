# Research: sources/linux/arch/arm/mach-tegra/iomap.h

## Purpose
- Contains ARM machine support logic for `iomap.h` within `sources/linux/arch/arm/mach-tegra`.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Important constants/macros include `__MACH_TEGRA_IOMAP_H, TEGRA_IRAM_BASE, TEGRA_IRAM_SIZE, TEGRA_ARM_PERIF_BASE, TEGRA_ARM_PERIF_SIZE, TEGRA_ARM_INT_DIST_BASE, TEGRA_ARM_INT_DIST_SIZE, TEGRA_TMR1_BASE, and 57 more`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `none in this file` or using `__MACH_TEGRA_IOMAP_H, TEGRA_IRAM_BASE, TEGRA_IRAM_SIZE, TEGRA_ARM_PERIF_BASE, TEGRA_ARM_PERIF_SIZE, and 60 more`.

## Dependencies
- Direct header dependencies include `linux/pgtable.h, linux/sizes.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-tegra/io.c, sources/linux/arch/arm/mach-tegra/irq.c, sources/linux/arch/arm/mach-tegra/platsmp.c, sources/linux/arch/arm/mach-tegra/pm.c, and 5 more`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `__MACH_TEGRA_IOMAP_H, TEGRA_IRAM_BASE, TEGRA_IRAM_SIZE, TEGRA_ARM_PERIF_BASE, TEGRA_ARM_PERIF_SIZE, TEGRA_ARM_INT_DIST_BASE, and 59 more` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
