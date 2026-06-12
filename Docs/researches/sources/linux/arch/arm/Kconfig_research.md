# Research: sources/linux/arch/arm/Kconfig

## Purpose
This is the central architecture policy file for 32-bit ARM Linux. It defines the `ARM` architecture symbol, selects generic kernel capabilities exposed by ARM, declares major boot/memory/ABI options, and includes the per-platform Kconfig trees that decide which SoCs and machine families are available.

## Important APIs/data structures
- `config ARM` is the root architecture symbol and contains a long list of `select` relationships enabling generic kernel features, tracing, DMA, security, BPF, compression formats, and platform infrastructure.
- Early architecture policy symbols include `ARM_HAS_GROUP_RELOCS`, `ARM_DMA_USE_IOMMU`, `ARM_PATCH_PHYS_VIRT`, `PHYS_OFFSET`, `PGTABLE_LEVELS`, `ARCH_MULTIPLATFORM`, and `USE_OF`.
- The `System Type` area includes `MMU`, `ARM_SINGLE_ARMV7M`, and pulls in `arch/arm/Kconfig.platforms` plus many `mach-*` Kconfig files.
- Later sections define CPU errata, bus support, kernel features, boot options, command-line policy, XIP/zImage/EFI settings, and power-management menus.

## Control flow
- The top-level `ARM` symbol establishes broad architecture capabilities used by generic kernel code and other Kconfig files.
- `System Type` controls whether the build is an MMU-enabled multiplatform kernel or a more specialized configuration such as ARMv7-M.
- `source "arch/arm/Kconfig.platforms"` and the long list of `mach-*` inclusions fan out into SoC/platform-specific menus.
- Boot configuration sections control DT vs. ATAG usage, appended DTB behavior, zImage placement, EFI stub support, and crash-dump/kexec related options.

## Dependencies
- Depends on a wide network of generic kernel Kconfig symbols and architecture-local subtrees.
- Feeds directly into `arch/arm/Makefile`, boot Makefiles, decompressor code, and numerous low-level ARM subsystems through config variables like `PHYS_OFFSET`, `ARCH_MULTIPLATFORM`, `AEABI`, `THUMB2_KERNEL`, and `AUTO_ZRELADDR`.

## Integration points
- This file is the policy hub connecting generic kernel infrastructure to ARM-specific implementation files.
- It explicitly includes `arch/arm/Kconfig.platforms`, `arch/arm/mm/Kconfig`, `arch/arm/common/Kconfig`, and many machine directories, so it defines the boundary between common ARM logic and SoC-specific logic.
- Boot and decompressor code depend on options here for text offsets, ROM boot mode, DT/ATAG handling, and EFI.

## Risks
- The file is large and highly coupled; changing a single `select`, default, or dependency can affect many downstream build paths.
- Several options intentionally trade portability for early-boot specialization, especially `ARCH_MULTIPLATFORM`, `ARM_PATCH_PHYS_VIRT`, `DEBUG_UNCOMPRESS`, `XIP_KERNEL`, and `ZBOOT_ROM`.
- Because the file pulls in many sub-Kconfigs, symbol naming drift can cause surprising menu disappearance or orphaned dependencies.

## Test/build signals
- Menu visibility and default symbol resolution are the main configuration-time signals.
- Downstream build behavior changes noticeably with options here: different machine directories compile, boot images choose different paths, and decompressor or EFI code is included/excluded.
- Successful multiplatform builds versus single-platform specialized builds are direct outcomes of the options declared here.
