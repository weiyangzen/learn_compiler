# Research: sources/linux/arch/loongarch/kvm/exit.c

## Purpose
This file is the central exception/exit dispatcher for LoongArch KVM guests. It emulates privileged guest instructions, MMIO/IOCSR accesses, hypercalls, disabled auxiliary-unit faults, and default exception injection decisions.

## Important APIs/Data Structures
The key entry points are `kvm_handle_fault()`, `kvm_emu_iocsr()`, `kvm_complete_iocsr_read()`, `kvm_emu_mmio_read()`, `kvm_complete_mmio_read()`, `kvm_emu_mmio_write()`, `kvm_complete_user_service()`, and `kvm_handle_hypercall()`. It heavily manipulates `struct kvm_vcpu`, `struct kvm_run`, LoongArch instruction unions, guest CSR state, and `kvm_fault_tables[]`.

## Control Flow
Guest exits arrive by exception code and are dispatched through `kvm_fault_tables`. GSPR faults decode trapped privileged instructions into CPUCFG, CSR, cache/idle, or IOCSR handlers. Memory faults first try `kvm_handle_mm_fault()` and fall back to MMIO emulation when the GPA is not backed by memory. Hypercalls either stay in-kernel (PV IPI/steal-time notification) or return to userspace for `KVM_EXIT_HYPERCALL`. Auxiliary-unit faults queue requests so FPU/LSX/LASX/LBT state is loaded lazily before re-entry.

## Dependencies
The file depends on LoongArch instruction encodings from `<asm/inst.h>`, KVM CSR helpers, MMIO and IOCSR bus helpers, tracepoints from `trace.h`, PMU ownership logic in `vcpu.c`, and the MMU path in `mmu.c`. It also assumes the vCPU world-switch code records trapped instruction word/address into `arch.badi` and `arch.badv`.

## Integration Points
`vcpu.c` calls `kvm_handle_fault()` from its exit loop, userspace sees `KVM_EXIT_MMIO`, `KVM_EXIT_LOONGARCH_IOCSR`, or `KVM_EXIT_HYPERCALL` based on the decisions here, and irqchip or device models can short-circuit userspace by answering bus reads/writes in-kernel. PV hypercalls also tie into VM feature negotiation in `vm.c` and vCPU attributes in `vcpu.c`.

## Risks
This file is correctness-critical: a bad decode can corrupt guest architectural state or inject the wrong exception. The MMIO/IOCSR read-completion paths rely on cached destination-register bookkeeping, so mismatches between exit/re-entry handling and these fields can silently clobber the wrong GPR. CSR emulation is intentionally partial and warns only once for unsupported IDs, which can hide repeated guest misuse.

## Test/Build Signals
Tracepoints like `trace_kvm_exit_*`, `trace_kvm_mmio`, and `trace_kvm_iocsr` are the main runtime observability hooks. Behavioral validation includes correct userspace exits for unsupported MMIO/IOCSR, successful in-kernel irqchip accesses, and correct exception injection for bad guest accesses or unsupported privileged instructions.
