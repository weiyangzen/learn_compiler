# Research: sources/linux/arch/openrisc/Kconfig

## Purpose
This Kconfig fragment defines configuration symbols for OpenRISC, anchoring the feature, platform, or debug menu exposed to the kernel configuration system.

## Important APIs/Data Structures
- Declares configuration symbols such as `OPENRISC`, `CPU_BIG_ENDIAN`, `MMU`, `GENERIC_HWEIGHT`, `NO_IOPORT_MAP`, `GENERIC_CSUM`.
- Selects supporting kernel capabilities including `ARCH_32BIT_OFF_T`, `ARCH_HAS_DMA_SET_UNCACHED`, `ARCH_HAS_DMA_CLEAR_UNCACHED`, `ARCH_HAS_SYNC_DMA_FOR_DEVICE`, `GENERIC_BUILTIN_DTB`, `COMMON_CLK`.
- Pulls in subordinate Kconfig fragments from `kernel/Kconfig.hz`.

## Control Flow
- Kconfig evaluates symbols in source order, starting with `OPENRISC`, `CPU_BIG_ENDIAN`, `MMU`, `GENERIC_HWEIGHT`, `NO_IOPORT_MAP` and then applying their `select`, `default`, and dependency rules.

## Dependencies
- Feature policy depends on the selected symbols `ARCH_32BIT_OFF_T`, `ARCH_HAS_DMA_SET_UNCACHED`, `ARCH_HAS_DMA_CLEAR_UNCACHED`, `ARCH_HAS_SYNC_DMA_FOR_DEVICE`, `GENERIC_BUILTIN_DTB`, `COMMON_CLK`.
- Additional menu content is sourced from `kernel/Kconfig.hz`.

## Integration Points
- This file anchors the OpenRISC architecture's build or configuration surface and coordinates the surrounding include tree and boot subdirectories.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- Configuration UIs should show symbols such as `OPENRISC`, `CPU_BIG_ENDIAN`, `MMU`, `GENERIC_HWEIGHT`, `NO_IOPORT_MAP`, `GENERIC_CSUM` when this fragment is loaded.
