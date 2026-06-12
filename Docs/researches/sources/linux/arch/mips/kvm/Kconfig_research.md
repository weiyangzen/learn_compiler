# Research: sources/linux/arch/mips/kvm/Kconfig

## Purpose
This Kconfig file exposes the MIPS virtualization menu and defines the build-time feature gates for KVM/MIPS. It is the policy layer that decides whether the rest of the MIPS KVM implementation can be built and which optional debug counters are compiled in.

## Important APIs/Data Structures
- `menuconfig VIRTUALIZATION` creates the architecture-visible virtualization submenu.
- `config KVM` defines the MIPS KVM module/driver switch.
- `config KVM_MIPS_DEBUG_COP0_COUNTERS` controls optional COP0 access histogram accounting used by `stats.c`.
- The `select` statements encode build-time dependencies on common KVM infrastructure such as `KVM_COMMON`, `KVM_MMIO`, and `KVM_GENERIC_HARDWARE_ENABLING`.

## Control Flow
- The file first imports the generic KVM configuration layer with `source "virt/kvm/Kconfig"`.
- If `VIRTUALIZATION` is disabled, the remaining options disappear entirely.
- Enabling `KVM` requires `CPU_SUPPORTS_VZ` and `MIPS_FP_SUPPORT`, which means the architecture code is only compiled for CPUs with MIPS VZ virtualization and floating-point support.
- Enabling `KVM_MIPS_DEBUG_COP0_COUNTERS` only affects builds where `KVM` is already selected, and adds shutdown-time access statistics rather than changing the execution model.

## Dependencies
- Hard depends on MIPS CPU support for VZ virtualization and FP support.
- Pulls in generic KVM dirty logging, MMIO, readonly memory, and common code via `select`.
- Indirectly controls whether objects listed in `arch/mips/kvm/Makefile` are included in the kernel build.

## Integration Points
- Governs whether the whole `arch/mips/kvm` subsystem is visible to the kernel build and to menuconfig users.
- The debug counter option directly affects whether `kvm_mips_dump_stats()` prints meaningful COP0 histograms.
- The selected generic KVM symbols are prerequisites for the MMU, MMIO, and VM lifecycle code used across the MIPS KVM sources.

## Risks
- The dependency on `MIPS_FP_SUPPORT` means KVM/MIPS is unavailable on targets that may support virtualization but not the required FP model expected by this implementation.
- The `select` chain can make the build succeed while hiding complexity from users; debugging unexpected KVM behavior may require understanding these transitive features.
- The debug counter option adds statistics overhead and shutdown-time logging, which is safe but not free.

## Test/Build Signals
- Primary build signal is whether `CONFIG_KVM` and optionally `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS` appear in the generated configuration.
- The help text is explicit that `KVM_MIPS_DEBUG_COP0_COUNTERS` should print a COP0 histogram at VM shutdown, which is the clearest runtime signal that the option is active.
