# Research: sources/linux/arch/arm64/kernel/cpufeature.c

## Purpose
This file is the arm64 CPU feature arbitration layer. It snapshots architectural ID registers from the boot CPU, merges later CPUs down to a sanitized system-wide minimum, derives kernel capabilities and userspace HWCAPs from those sanitized values, and rejects or taints CPUs that do not fit the finalized contract.

## Important APIs and Data Structures
- `elf_hwcap`, `compat_elf_hwcap*`: bitmaps exported to userspace through auxv and `/proc/cpuinfo` feature strings.
- `system_cpucaps`, `boot_cpucaps`, `cpucap_ptrs[]`: the core capability state used for static keys, alternatives, errata, and per-CPU enable callbacks.
- `struct arm64_ftr_reg` and `struct arm64_ftr_bits`: describe each tracked feature register, how fields are compared, and what the safe fallback is.
- `init_cpu_features()`: seeds sanitized register state from the boot CPU, including optional SVE/SME vector-length maps and MPAM/MTE registers.
- `update_cpu_features()`: merges a secondary CPU into the sanitized state and emits taint-worthy sanity warnings on strict mismatches.
- `read_sanitised_ftr_reg()`: central accessor for the finalized register view.
- `update_cpu_capabilities()`, `enable_cpu_capabilities()`, `verify_local_cpu_caps()`: capability discovery, global enablement, and hotplug verification pipeline.
- `setup_boot_cpu_features()`, `setup_system_features()`, `setup_user_features()`: the three main initialization phases for boot CPU state, system-wide finalized state, and user-visible features.
- `try_emulate_mrs()` / `do_emulate_mrs()`: emulate selected ID register reads for userspace from the sanitized model.

## Control Flow
Boot starts with `cpuinfo_store_boot_cpu()` in `cpuinfo.c`, then `init_cpu_features()` here records the boot CPU's register values into sorted feature-register tables. `setup_boot_cpu_features()` builds the cpucap indirection table, optionally disables pseudo-NMI on known-bad firmware, detects boot/local capabilities, enables boot-scoped callbacks, and patches boot alternatives.

As secondary CPUs come online, `cpuinfo_store_cpu()` feeds `update_cpu_features()`, which compares raw register values against the boot snapshot with `check_update_ftr_reg()`. Mismatched fields are reduced to a safe value in `update_cpu_ftr_reg()`, and strict mismatches taint the kernel. Before system finalization, secondary CPUs can still widen the observed capability set through `update_cpu_capabilities(SCOPE_LOCAL_CPU)`.

Once the platform has enumerated CPUs, `setup_system_capabilities()` finalizes the system contract: detect system-scoped capabilities from sanitized registers, enable them across online CPUs, apply alternatives globally, and log detected features. `setup_system_features()` then performs follow-on setup such as linear-map splitting, KPTI NG mappings, and SVE/SME setup. After finalization, `check_local_cpu_capabilities()` switches from discovery to enforcement and parks CPUs that miss required capabilities, vector lengths, hypervisor limits, or MPAM properties.

User-visible state is derived later in `setup_user_features()`, which fixes up trapped user feature exposure, populates AArch64 and compat HWCAP bitmaps, and enables MRS emulation against the sanitized register set so userspace sees a stable contract even on heterogeneous systems.

## Dependencies
- Consumes per-CPU register snapshots from `cpuinfo.c`.
- Depends heavily on arch helpers from `asm/cpufeature.h`, `asm/sysreg.h`, `asm/fpsimd.h`, `asm/mmu.h`, `asm/kvm_host.h`, `asm/mte.h`, `asm/mpam.h`, and `asm/spectre.h`.
- Uses `stop_machine()` to run non-boot capability enablement in a context where PSTATE-sensitive changes persist.
- Interacts with device tree only for pseudo-NMI firmware quirk detection.
- Relies on alternative patching and static keys, so capability decisions affect generated control flow in assembly entry paths.

## Integration Points
- `cpuinfo.c` calls `init_cpu_features()` and `update_cpu_features()`.
- `debug-monitors.c`, `entry-common.c`, `entry.S`, and other low-level files query `system_supports_*()` or `this_cpu_has_cap()` decisions that originate here.
- KVM and user MRS emulation consume sanitized ID registers from `read_sanitised_ftr_reg()`.
- Userspace ABI exposure flows through `cpu_get_elf_hwcap*()`, compat HWCAPs, and `/proc/cpuinfo` feature strings.
- EFI, MTE, BTI, SVE, SME, PAN, KPTI, MPAM, and Spectre mitigations all depend on cpucap enable callbacks or alternatives selected here.

## Risks
- The file is a global policy choke point: a bad safe-value rule, strictness mask, or capability matcher can silently mis-advertise ISA support or incorrectly reject CPUs.
- Ordering matters. Before `system_capabilities_finalized()`, the code is still discovering features; after finalization it must only verify. Mixing those phases would make hotplug behavior unsafe.
- Heterogeneous AArch32 support is especially fragile. The `allow_mismatched_32bit_el0` path pins at least one capable CPU online and mutates compat HWCAP exposure late.
- Vector-length handling for SVE/SME is not just boolean capability detection; mismatched VQ maps can kill secondary CPUs even when base ID registers look acceptable.
- MRS emulation must track the sanitized model accurately or userspace can observe features that disappear on migration.

## Test/Build Signals
- Strongly gated by many `CONFIG_*` options: `CONFIG_COMPAT`, `CONFIG_ARM64_SVE`, `CONFIG_ARM64_SME`, `CONFIG_ARM64_PSEUDO_NMI`, `CONFIG_KVM`, `CONFIG_ARM64_MTE`, and mitigation configs.
- Build-time alternatives and static keys are a major signal that this file participates in early boot patching, not just runtime checks.
- Uses `early_param`, `subsys_initcall_sync`, and `__init` setup functions, so init ordering is part of the contract.
- Runtime signals include `pr_info("detected: ...")`, `SANITY CHECK` warnings, kernel tainting with `TAINT_CPU_OUT_OF_SPEC`, and CPU parking via `cpu_die_early()` / `cpu_panic_kernel()`.
- No dedicated tests are embedded here; validation is primarily boot/hotplug behavior, userspace HWCAP visibility, and successful alternative patching on mixed-CPU systems.
