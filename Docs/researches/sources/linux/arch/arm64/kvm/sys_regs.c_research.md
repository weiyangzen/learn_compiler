# Research: sources/linux/arch/arm64/kvm/sys_regs.c

## Purpose
This file is the arm64 KVM system-register virtualization core. It decodes trapped sysreg/coprocessor accesses, dispatches them through descriptor tables, maintains the vCPU sysreg backing store, mediates userspace `KVM_{GET,SET}_ONE_REG` access, sanitizes architected ID registers, and programs trap policy for features like PMU, debug, timers, GIC sysregs, nested virtualization, and cache control.

## Important APIs/data structures
- `struct sys_reg_desc`: descriptor table entry with encoding fields, trap handler, reset callback, backing-store index, userspace get/set hooks, and runtime visibility callback.
- `struct sys_reg_params`: normalized decode of a trapped access (`Op0/Op1/CRn/CRm/Op2`, direction, value).
- `struct sr_loc`: internal description of whether a sysreg currently lives in memory, a loaded CPU register, or a translated EL2/EL1 mapping.
- `vcpu_read_sys_reg()` / `vcpu_write_sys_reg()`: central read/write helpers that reconcile in-memory state with live CPU state and EL2-to-EL1 mappings.
- Trap handlers such as `access_rw()`, `access_vm_reg()`, `access_gic_sgi()`, `access_arch_timer()`, `access_pmcr()`, `trap_debug_regs()`, `trap_loregion()`, and `undef_access()`.
- Exported interfaces: `kvm_handle_sys_reg()`, `kvm_handle_cp15_32()`, `kvm_handle_cp15_64()`, `kvm_handle_cp14_32()`, `kvm_handle_cp14_64()`, `kvm_handle_cp14_load_store()`, `kvm_arm_sys_reg_get_reg()`, `kvm_arm_sys_reg_set_reg()`, `kvm_sys_reg_get_user()`, `kvm_sys_reg_set_user()`, `kvm_finalize_sys_regs()`, `kvm_reset_sys_regs()`, `kvm_calculate_traps()`, `kvm_set_vm_id_reg()`.
- Large static descriptor tables: `sys_reg_descs[]`, `cp15_regs[]`, `cp15_64_regs[]`, `cp14_regs[]`, `cp14_64_regs[]`.

## Control flow
- Trap-time path:
  `kvm_handle_sys_reg()` decodes ESR into `sys_reg_params`, optionally lets `triage_sysreg_trap()` redirect/special-case it, searches descriptor tables, emits tracepoints, and invokes the selected `access()` callback. AArch32 CP14/CP15 handlers follow the same descriptor-driven model with alternate decode paths.
- State access path:
  `vcpu_read_sys_reg()` and `vcpu_write_sys_reg()` first call `locate_register()` to decide whether a register is only in the vCPU array, is currently loaded in hardware, or is an EL2 register mapped onto EL1 state when running in nVHE/VHE hypervisor context. Special cases like `CNTHCTL_EL2` merge EL1-backed and memory-backed bits.
- Reset/finalization path:
  `kvm_reset_sys_regs()` walks descriptor tables and calls each `reset()` hook or default initializer. `kvm_finalize_sys_regs()` performs feature-dependent final adjustments after VM/vCPU configuration is known.
- Userspace register access path:
  `kvm_arm_sys_reg_{get,set}_reg()` delegate to `kvm_sys_reg_{get,set}_user()`, which map a KVM one-reg ID to a descriptor, enforce visibility/RAZ/WI semantics, and then use custom or generic get/set logic.
- ID register policy path:
  helpers such as `arm64_check_features()` compare proposed userspace values against KVM-sanitized limits and writable masks per field, preventing exposure of host-only or unsafe features.
- Trap policy computation:
  `kvm_calculate_traps()` derives the HCR/CPTR/MDCR-style trap configuration for a vCPU based on enabled features such as PMU, debug, timer access, SVE/SME/PtrAuth, and nested virtualization state.

## Dependencies
- Linux/KVM core headers: `linux/kvm_host.h`, `linux/mm.h`, `linux/uaccess.h`, `linux/bsearch.h`, `linux/cacheinfo.h`.
- Arm64 architecture helpers: `asm/sysreg.h`, `asm/esr.h`, `asm/kvm_arm.h`, `asm/kvm_emulate.h`, `asm/kvm_nested.h`, `asm/kvm_mmu.h`, `asm/perf_event.h`, `asm/debug-monitors.h`.
- Other KVM subsystems:
  `vgic/vgic.h` for GIC sysreg emulation and SGI dispatch,
  timer helpers via `kvm/arm_arch_timer.h` interfaces,
  PMU/debug subsystems via KVM arch helpers,
  trace definitions in local `trace.h`.

## Integration points
- VGIC:
  GICv3/GICv5 sysreg accesses are forwarded into VGIC helpers (`vgic_v3_dispatch_sgi()`, `vgic_v3_deactivate()`, SRE/ICC ID exposure) and depend on VM IRQ-controller configuration.
- Timer virtualization:
  trapped `CNT*` sysregs are translated into `kvm_arm_timer_{read,write}_sysreg()` operations and userspace accesses adjust per-vCPU timer offsets.
- PMU/debug:
  PMU trap handlers interact with counter backing registers, request PMU reloads, and consult guest privilege/user enable bits. Debug trap handlers update `vcpu_debug_state` ownership and breakpoint/watchpoint arrays.
- VM feature model:
  ID register reset/finalization is coupled to VM-wide sanitized feature registers and to other setup code such as VGIC finalization.
- Debugfs/tracing:
  tracepoints in `trace_handle_exit.h` / `trace_arm.h` expose trap activity, and debugfs helpers created here provide sysreg/ID-reg observability.

## Risks
- This file centralizes many architecture feature gates, so incorrect visibility or field sanitization can silently expose unsupported CPU features to guests.
- The live-register vs backing-store split is subtle; mistakes in `locate_register()` or translation helpers can desynchronize state across world switches, especially for EL2/EL1 mapped registers under nested virtualization or VHE.
- PMU and debug access control is privilege-sensitive; wrong trap policy can leak host behavior or break guest tooling.
- Descriptor tables are manually maintained and large. Encoding or callback mismatches are easy to introduce and hard to notice without targeted tests.

## Test/build signals
- Build signal: this file must compile against a wide spread of arm64 KVM feature configs because it references PMU, debug, timer, GIC, nested-virt, and random architectural feature macros in one unit.
- Runtime signal: trap flow is observable through `kvm_handle_sys_reg`, `kvm_sys_access`, `kvm_arm_set_dreg32`, timer, nested exception, and forwarding tracepoints.
- Userspace API signal: `KVM_GET_ONE_REG` / `KVM_SET_ONE_REG` on arm64 sysregs and ID registers exercise the descriptor lookup and sanitization paths.
- Boot/run signal: guests enabling PMU, touching debug registers, using GIC CPU-interface sysregs, or reading timers depend directly on this file’s dispatch and reset logic.
