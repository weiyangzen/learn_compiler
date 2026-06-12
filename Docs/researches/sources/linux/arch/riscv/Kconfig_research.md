# Research: sources/linux/arch/riscv/Kconfig

## Purpose
This is the main RISC-V architecture Kconfig file. It defines the architecture feature model, toolchain capability probes, ISA extension options, boot/runtime knobs, and links in SoC, errata, vendor-extension, KVM, and ACPI submenus.

## Important APIs/data structures
Important symbols include the architecture selectors (`RISCV`, `ARCH_RV32I`, `ARCH_RV64I`, `MMU`), ISA extensions (`RISCV_ISA_C`, `RISCV_ISA_V`, `RISCV_ISA_ZBA/ZBB/ZBC/ZBKB/ZABHA/ZACAS`, cache-block extensions, vendor options), platform hooks (`NONPORTABLE`, `SMP`, `NUMA`, `RISCV_ALTERNATIVE`), and boot features (`EFI_STUB`, `BUILTIN_DTB`, `RELOCATABLE`, `RANDOMIZE_BASE`, `CMDLINE*`).

## Control flow
Kconfig control flow is menu-driven. This file sources `Kconfig.socs`, `Kconfig.errata`, and `Kconfig.vendor`, then gates later options through dependencies and choices. Toolchain feature symbols are probed first, which in turn control whether later ISA and crypto-related options are even visible.

## Dependencies
It depends on the global kernel Kconfig framework and on many external menus such as `kernel/Kconfig.hz`, `drivers/cpuidle/Kconfig`, `drivers/cpufreq/Kconfig`, `arch/riscv/kvm/Kconfig`, and `drivers/acpi/Kconfig`.

## Integration points
Downstream build files consume these symbols for compiler flags, object selection, DTB lists, errata patching, and boot image generation. The file is also where RISC-V-specific kernel behavior is surfaced to defconfig and menuconfig users.

## Risks
This file is a policy hub, so dependency mistakes can expose impossible combinations or hide required ones. Toolchain and ISA dependency chains are particularly fragile because incorrect gating may compile code paths that the assembler or hardware cannot support.

## Test/build signals
Useful signals are `menuconfig` visibility behaving as expected, defconfig generation for 32-bit and 64-bit flows, and successful builds across portable/nonportable, MMU/nommu, and extension-enabled configurations.
