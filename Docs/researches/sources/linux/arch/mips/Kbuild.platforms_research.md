# Research: sources/linux/arch/mips/Kbuild.platforms

## Purpose
This file maps top-level MIPS platform Kconfig symbols to build directories and then pulls in each selected platform's `Platform` make fragment. It is the architecture-wide dispatch table from configuration to platform subtree.

## Important APIs/Data Structures
The key structure is the set of `platform-$(CONFIG_...) += <dir>/` assignments.
`platform-y` is the aggregated result that `arch/mips/Kbuild` consumes.
The final `include $(patsubst ... $(platform-y))` turns enabled platform directories into additional make logic.

## Control Flow
Make evaluates each `platform-$(CONFIG_...)` line, building `platform-y` from the symbols enabled in `.config`. The final `include` then loads each selected platform's `Platform` file, which typically contributes platform-specific flags, libraries, image formats, or linker inputs.

## Dependencies
It depends on a large set of Kconfig symbols such as `CONFIG_MIPS_ALCHEMY`, `CONFIG_ATH79`, and `CONFIG_MIPS_MALTA`. It also depends on each referenced platform directory actually providing a `Platform` file.

## Integration Points
This file is included from `arch/mips/Kbuild`. The directories it selects contain board code, SoC code, and additional build rules. For the subset here, `CONFIG_MIPS_ALCHEMY` routes the build into `arch/mips/alchemy/`.

## Risks
The table must stay synchronized with Kconfig and directory layout. Renaming a config symbol or a platform directory without updating this file silently breaks that platform. The shared `sgi-ip22/` mapping for both `SGI_IP22` and `SGI_IP28` is an intentional coupling that can surprise maintainers.

## Test/Build Signals
An enabled platform should appear in `platform-y` and have its `Platform` fragment included. Missing `Platform` files or stale symbol names fail during make evaluation rather than at runtime.
