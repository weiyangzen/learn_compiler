# Research: sources/linux/arch/powerpc/kvm/trace_hv.h

## Purpose
Defines Book3S HV KVM tracepoints for guest entry/exit, page-fault handling, hypercall entry/exit, vcore scheduling, and optional nested/latency statistics.

## Important APIs/Data Structures
Large symbolic macro tables map hypercall numbers, KVM resume results, and hypercall return codes to names. The main events are `kvm_guest_enter`, `kvm_guest_exit`, `kvm_page_fault_enter`, `kvm_page_fault_exit`, `kvm_hcall_enter`, `kvm_hcall_exit`, `kvmppc_run_core`, `kvmppc_vcore_blocked`, `kvmppc_vcore_wakeup`, `kvmppc_run_vcpu_enter`, `kvmppc_run_vcpu_exit`, and conditional `kvmppc_vcpu_stats`.

## Control Flow
This header only declares trace events. HV KVM runtime code emits them around guest transitions, page-fault setup/teardown, hypercall handling, vcore sleep/wakeup, and optional pseries timing counters. The symbolic tables drive readable `TP_printk` output rather than raw numeric codes.

## Dependencies
Depends on `linux/tracepoint.h`, `trace_book3s.h`, `asm/hvcall.h`, and `asm/kvm_asm.h`. Some events are conditioned on `CONFIG_PPC_PSERIES`.

## Integration Points
This is the HV-mode observability surface for the generic PowerPC KVM core and Book3S HV backend. It complements `trace_pr.h` by covering hypervisor-mode specific concepts like vcores, hypercalls, and page-fault HPTE handling.

## Risks
The hypercall symbol table is very large and can drift from architecture definitions over time, making trace output wrong without causing compile failures. Tracepoint payloads also expose backend structure details such as HPTE words and `vcpu->arch` fields, so callers and trace schema must evolve together.

## Test/Build Signals
Build signals include successful generation of many trace events under HV-enabled configs. Runtime validation should confirm readable hypercall names, exit names, and vcore scheduling traces on Book3S HV guests, with `kvmppc_vcpu_stats` only appearing when the pseries-specific condition is met.
