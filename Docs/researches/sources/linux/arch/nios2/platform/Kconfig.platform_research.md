# Research: sources/linux/arch/nios2/platform/Kconfig.platform

## Purpose
This Kconfig fragment defines configuration symbols for Nios II, anchoring the feature, platform, or debug menu exposed to the kernel configuration system.

## Important APIs/Data Structures
- Declares configuration symbols such as `NIOS2_MEM_BASE`, `NIOS2_DTB_AT_PHYS_ADDR`, `NIOS2_DTB_PHYS_ADDR`, `BUILTIN_DTB`, `BUILTIN_DTB_NAME`, `NIOS2_ARCH_REVISION`.
- Selects supporting kernel capabilities including `GENERIC_BUILTIN_DTB`.

## Control Flow
- Kconfig evaluates symbols in source order, starting with `NIOS2_MEM_BASE`, `NIOS2_DTB_AT_PHYS_ADDR`, `NIOS2_DTB_PHYS_ADDR`, `BUILTIN_DTB`, `BUILTIN_DTB_NAME` and then applying their `select`, `default`, and dependency rules.

## Dependencies
- Feature policy depends on the selected symbols `GENERIC_BUILTIN_DTB`.

## Integration Points
- This file ties platform selection into Nios II boot/setup code and is built according to `sources/linux/arch/nios2/platform/Kconfig.platform` and `Makefile`.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- Configuration UIs should show symbols such as `NIOS2_MEM_BASE`, `NIOS2_DTB_AT_PHYS_ADDR`, `NIOS2_DTB_PHYS_ADDR`, `BUILTIN_DTB`, `BUILTIN_DTB_NAME`, `NIOS2_ARCH_REVISION` when this fragment is loaded.
