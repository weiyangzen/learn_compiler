# Research: sources/linux/arch/arm64/Kconfig

## Purpose
This is the primary configuration definition for the arm64 architecture. It establishes the architecture identity, selects generic kernel capabilities, defines arm64-specific address-space/page-table geometry, exposes platform and feature menus, enumerates CPU errata workarounds, and gates virtualization, compat mode, security hardening, boot, firmware, and power-management options.

## Important APIs/data structures
- Root architecture symbol: `config ARM64`.
- Architecture capability selects: large blocks of `select ARCH_*`, `HAVE_*`, `GENERIC_*`, `ARM_GIC*`, `ARM_PSCI_FW`, `VDSO_GETRANDOM`, etc.
- Memory/address layout controls:
  - `ARM64_CONT_PTE_SHIFT`, `ARM64_CONT_PMD_SHIFT`
  - `ARCH_MMAP_RND_BITS_{MIN,MAX}`
  - `ARCH_MMAP_RND_COMPAT_BITS_{MIN,MAX}`
  - `PGTABLE_LEVELS`
  - page-size choice `ARM64_{4K,16K,64K}_PAGES`
  - VA-size choice `ARM64_VA_BITS_{36,39,42,47,48,52}`
  - `ARM64_VA_BITS`, `ARM64_PA_BITS`, `ARM64_LPA2`
  - `KASAN_SHADOW_OFFSET`
- Architecture integration toggles:
  - `ARCH_SUPPORTS_UPROBES`
  - `COMPAT`, `COMPAT_VDSO`, `THUMB2_COMPAT_VDSO`
  - `XEN`, `XEN_DOM0`
  - `RELOCATABLE`, `RANDOMIZE_BASE`, `RANDOMIZE_MODULE_REGION_FULL`
  - `EFI`, `DMI`
- Feature menus for architectural extensions such as:
  - pointer authentication `ARM64_PTR_AUTH`, `ARM64_PTR_AUTH_KERNEL`
  - BTI `ARM64_BTI`, `ARM64_BTI_KERNEL`
  - MTE `ARM64_MTE`
  - AMU, TLB range, MPAM, E0PD, EPAN, POE, HAFT, GCS, LSUI, SVE, SME, pseudo-NMI
- Extensive errata symbols, for example `ARM64_ERRATUM_*`, `CAVIUM_ERRATUM_*`, `QCOM_*`, `ROCKCHIP_*`, `AMPERE_*`.
- External menu inclusions:
  - `source "arch/arm64/Kconfig.platforms"`
  - `source "drivers/acpi/Kconfig"`
  - `source "arch/arm64/kvm/Kconfig"`
  - others for power, cpuidle, cpufreq, livepatch.

## Control flow
- Kconfig evaluation begins with `ARM64`, which force-enables the architecture and selects a large baseline of generic subsystems the arm64 port requires.
- Early definitions compute defaults for page-table layout, mmap entropy, and KASAN shadow placement from page size and chosen VA width.
- The file then includes `Kconfig.platforms`, letting board/SoC selections add further dependencies and selects.
- The main body is organized into thematic menus: errata workarounds, page-size and address-space choices, compat/AArch32 support, architectural features by Arm version, security hardening, boot options, firmware, power management, and external subsystem menus.
- Many symbols are pure capability gates or toolchain probes (`cc-option`, `as-instr`), which in turn enable or disable downstream features such as PAC, BTI, MTE, or shadow call stack support.
- Symbols like `XEN`, `COMPAT_VDSO`, `RELOCATABLE`, `RANDOMIZE_BASE`, and `EFI` connect arm64 core configuration to major runtime subsystems implemented elsewhere.

## Dependencies
- Generic Kconfig infrastructure, toolchain probe functions, and many global symbols from core kernel menus.
- References arm64 platform menu definitions in `Kconfig.platforms`.
- Depends on build-tool capabilities for several features (`cc-option`, `as-instr` checks).

## Integration points
- Drives the arm64 build graph, feature compilation, ABI shape, and runtime subsystem inclusion across the architecture tree.
- Supplies the config predicates used in `arch/arm64/Kbuild` and many arm64 source files.
- Connects arm64-specific concerns with generic kernel Kconfig menus for ACPI, KVM, power management, and livepatch.

## Risks
- This file encodes architecture policy as much as mechanism; changing defaults can alter ABI, memory layout, security posture, or boot requirements.
- Some features depend on both hardware and firmware correctness, and the help text explicitly notes broken firmware risks for AMU and similar extensions.
- The large number of errata options and toolchain probes makes regression review difficult.

## Test/build signals
- Valid `.config` generation and successful arm64 builds across representative page sizes, VA sizes, and feature combinations are the main build signals.
- Runtime signals include correct boot under EFI/DT/ACPI, expected HWCAP/ABI exposure, working compat mode, and stability under enabled security/extension features.
