# Research: sources/linux/arch/loongarch/kvm/main.c

## Purpose
This file performs LoongArch KVM backend initialization and per-CPU virtualization enablement. It sets up guest-CSR classification, per-CPU VMCS-like context, VPID management, device registration, and module init/exit hooks.

## Important APIs/Data Structures
Key entry points are `get_gcsr_flag()`, `kvm_check_vpid()`, `kvm_init_vmcs()`, `kvm_arch_enable_virtualization_cpu()`, `kvm_arch_disable_virtualization_cpu()`, `kvm_loongarch_init()`, and `kvm_loongarch_exit()`. Important data includes `gcsr_flag[]`, `vpid_mask`, `struct kvm_context __percpu *vmcs`, and `struct kvm_world_switch *kvm_loongarch_ops`.

## Control Flow
Initialization starts at module load: `kvm_loongarch_init()` checks for LVZ support, `kvm_loongarch_env_init()` allocates per-CPU context and world-switch ops, discovers VPID width, initializes CSR access flags, registers perf callbacks, and registers IPI/EIOINTC/PCH-PIC/DMSINTC devices. Per-CPU enablement programs root guest-control CSRs, flushes TLBs, and resets `last_vcpu`. On each vCPU entry, `kvm_check_vpid()` compares cached version/CPU affinity and refreshes VPID state when migration or global flushes invalidate the old identity.

## Dependencies
The file depends on low-level CSR operations, TLB flushing, CPU feature discovery, world-switch assembly exports from `switch.S`, perf callbacks, and all irqchip device registration helpers. It also assumes a CSR numbering contract shared with `vcpu.c` and `exit.c`.

## Integration Points
`vcpu.c` uses `get_gcsr_flag()` to choose software vs hardware CSR emulation, `mmu.c` and `tlb.c` rely on the VPID/TLB management policy, and module init ties the whole backend into generic KVM via `kvm_init()`. The device registration done here is what makes userspace-createable irqchips available later.

## Risks
The `gcsr_flag[]` table is an architectural truth source; misclassifying a CSR as hardware or software breaks emulation semantics globally. VPID rollover and migration logic is also correctness-critical because stale guest TLB entries can become cross-vCPU memory-corruption bugs.

## Test/Build Signals
Boot/module-load logs around “Hardware virtualization not available” and device-registration failures are immediate signals. Runtime validation includes successful per-CPU enable/disable flows, proper VPID changes under migration/flush, and correct registration of all irqchip device types.
