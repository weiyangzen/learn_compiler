# Research: sources/linux/arch/mips/kvm/Makefile

## Purpose
This Makefile assembles the MIPS KVM object graph. It defines which source files become part of the `kvm.o` aggregate, which files are conditional on CPU features, and which TLB support code is always linked into the MIPS architecture build.

## Important APIs/Data Structures
- `include $(srctree)/virt/kvm/Makefile.kvm` imports generic KVM build rules.
- `ccflags-y += -Ivirt/kvm -Iarch/mips/kvm` ensures local code can include generic and MIPS-specific KVM headers.
- `kvm-y` lists the core object files linked into `kvm.o`.
- `kvm-$(CONFIG_CPU_HAS_MSA)` and `kvm-$(CONFIG_CPU_LOONGSON64)` add feature-specific objects.
- `obj-$(CONFIG_KVM) += kvm.o` makes the aggregated KVM object conditional on `CONFIG_KVM`.
- `obj-y += tlb.o` links `tlb.c` unconditionally into the architecture, because TLB helpers are needed from host kernel context.

## Control Flow
- The file first imports generic KVM make logic, then adds include paths needed by the local sources.
- It conditionally adds `msa.o` when the CPU advertises MSA support and `loongson_ipi.o` for Loongson64.
- The primary KVM binary is composed from `mips.o`, `emulate.o`, `entry.o`, `interrupt.o`, `stats.o`, `fpu.o`, `hypcall.o`, `mmu.o`, and `vz.o`.
- `tlb.o` is outside the `kvm.o` aggregate and is always built into the architecture tree, reflecting its role in low-level root-TLB handling.

## Dependencies
- Depends directly on configuration symbols from `Kconfig`: `CONFIG_KVM`, `CONFIG_CPU_HAS_MSA`, and `CONFIG_CPU_LOONGSON64`.
- Depends on `virt/kvm/Makefile.kvm` for the generic KVM build framework.
- Encodes the architectural split between common KVM module code and host-resident TLB code.

## Integration Points
- Drives whether assembly helpers like `fpu.S` and `msa.S` participate in the final KVM build.
- Makes `tlb.c` available even outside the core KVM object, which matches its exported-symbol role and its use from low-level exception/TLB paths.
- Couples the rest of the MIPS KVM subsystem to generic KVM include conventions through `ccflags-y`.

## Risks
- Because `tlb.o` is unconditional, build or linkage issues in that file affect more than just `CONFIG_KVM=y` configurations.
- Feature-conditional objects mean behavior differs materially across CPU families; reproducing issues requires matching the same config symbols.
- The object list is manually curated, so omissions or ordering mistakes can silently drop functionality from `kvm.o`.

## Test/Build Signals
- Successful build should produce `kvm.o` only when `CONFIG_KVM` is enabled and should always produce `tlb.o`.
- Presence or absence of `msa.o` and `loongson_ipi.o` in build logs is a direct signal for feature-specific compilation.
