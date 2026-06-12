# Research: sources/linux/arch/parisc/Kconfig

## Purpose
Top-level parisc architecture configuration menu defining platform capabilities, CPU classes, MMU and cache assumptions, toolchain requirements, and feature-selection policy.

## Important APIs/Data Structures
- build outputs: `//parisc.wiki.kernel.o`, `//www.tldp.o`
- config symbols: `PARISC`, `CPU_BIG_ENDIAN`, `MMU`, `STACK_GROWSUP`, `GENERIC_LOCKBREAK`, `ARCH_HAS_ILOG2_U32`, `ARCH_HAS_ILOG2_U64`, `GENERIC_BUG`, `GENERIC_BUG_RELATIVE_POINTERS`, `GENERIC_CSUM`

## Control Flow
The runtime behavior is centered on the functions and labels defined here; the file wires architecture-specific state into generic kernel subsystems using the declarations visible in this translation unit.

## Dependencies
- Pulls additional configuration from `kernel/Kconfig.hz`, `drivers/parisc/Kconfig`

## Integration Points
- Shapes the entire parisc build by defining core architecture capabilities and by sourcing subordinate menus such as `kernel/Kconfig.hz` and `drivers/parisc/Kconfig`.
- The symbols selected here gate code in parisc `arch/`, MM, drivers, and common kernel subsystems.

## Risks
Configuration files are policy-heavy: toggling defaults or dependencies can silently reshape what the architecture builds or promises to support.

## Test/Build Signals
The practical signal is whether `make *config` presents the options with the intended defaults and whether the resulting configuration builds the expected architecture feature set.
