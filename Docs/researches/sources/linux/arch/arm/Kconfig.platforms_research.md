# Research: sources/linux/arch/arm/Kconfig.platforms

## Purpose
This file defines a compact platform-selection layer for ARM that sits between generic architecture policy and the much larger machine-specific Kconfig files. It chooses CPU-family groupings and introduces several standalone or smaller platform menus.

## Important APIs/data structures
- CPU-family selectors include `ARCH_MULTI_V4`, `ARCH_MULTI_V4T`, `ARCH_MULTI_V5`, `ARCH_MULTI_V6`, `ARCH_MULTI_V7`, `ARCH_MULTI_V6_V7`, and `ARCH_MULTI_CPU_AUTO`.
- Standalone platform symbols in this file include `ARCH_VIRT`, `ARCH_AIROHA`, `MACH_ASM9260`, `ARCH_HPE`, `ARCH_MOXART`, `ARCH_NSPIRE`, `ARCH_RDA`, `ARCH_SUNPLUS`, and `ARCH_UNIPHIER`.
- Nested platform-specific options include `ARCH_HPE_GXP`, `MACH_UC7112LX`, and `SOC_SP7021`.

## Control flow
- Users first pick or inherit a CPU-family multiplaform bucket, which in turn selects CPU-class symbols and related capabilities like `HAVE_SMP`.
- Platform symbols then become available according to those CPU-family constraints and endianness requirements.
- Some menuconfigs, such as `ARCH_HPE`, `ARCH_MOXART`, and `ARCH_SUNPLUS`, open secondary nested options only when the parent is enabled.

## Dependencies
- Depends on `MMU` through the surrounding menu in `arch/arm/Kconfig`.
- Feeds into `arch/arm/Makefile`, which maps many `CONFIG_ARCH_*` values to machine directory names and text-offset decisions.

## Integration points
- This file is one of the first branching points that decides which platform trees and CPU tuning paths become relevant to the rest of the architecture build.
- It coordinates with later `mach-*` Kconfig inclusions by preselecting CPU and infrastructure capabilities.

## Risks
- Incorrect CPU-family grouping can invalidate downstream assumptions about instruction set, SMP availability, and toolchain compatibility.
- Some entries carry linker/toolchain constraints directly, such as the LLD version gating on old multiv4/multiv4t combinations.

## Test/build signals
- Menu visibility and symbol defaults are the main configuration signals.
- Successful selection propagates into machine-directory inclusion and compiler tuning choices in the ARM Makefile.
