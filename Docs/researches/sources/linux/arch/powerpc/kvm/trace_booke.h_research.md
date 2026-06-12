# Research: sources/linux/arch/powerpc/kvm/trace_booke.h

## Purpose
Defines BookE-specific KVM tracepoints for guest exits, shadow/guest TLB writes, PFN reference release, and queued interrupt priorities.

## Important APIs/Data Structures
The major trace events are `kvm_exit`, `kvm_booke206_stlb_write`, `kvm_booke206_gtlb_write`, `kvm_booke206_ref_release`, and `kvm_booke_queue_irqprio`. The header also defines symbolic tables for BookE exit numbers and interrupt priorities, with config-dependent additions for SPE and e500mc AltiVec support.

## Control Flow
Like other trace headers, this file is declarative: including translation units generate trace helpers, and runtime KVM code calls those helpers when exits occur, guest or shadow TLB entries are written, host PFN references are dropped, or interrupt priorities are queued.

## Dependencies
Depends on `linux/tracepoint.h`, BookE IRQ priority constants, and the trace generation footer. The event payloads assume access to `struct kvm_vcpu` helpers like `kvmppc_get_pc()` and BookE shared state fields.

## Integration Points
`e500_mmu.c`, `e500_mmu_host.c`, and BookE exit paths use these tracepoints directly. This header is the observability layer for the e500 MMU/shadow-MMU code in the listed subset.

## Risks
As with any trace schema, stale symbolic mappings produce misleading diagnostics. The config-conditional priority tables also mean trace readability varies by kernel configuration, so consumers must understand which optional names may or may not appear.

## Test/Build Signals
Build signals are successful generation of the trace helpers and successful compilation of callers that reference them. Runtime validation should show TLB write/release traces during e500 guest MMU activity and symbolic exit/priority names on BookE traps.
