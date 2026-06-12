# Research: sources/linux/arch/s390/kvm/trace.h

## Purpose
This header defines the lower-level KVM s390 tracepoints used around SIE entry/exit, intercepted instructions and program interrupts, page-fault assist, storage-key activity, and selected emulated instruction handlers such as SIGP, DIAG, LCTL/STCTL, STSI, STFL, STAP, and STHYI.

## Important APIs/Data Structures
The key abstractions are the `VCPU_*_COMMON` macros that standardize VCPU identity and PSW capture, plus `TRACE_EVENT` definitions like `kvm_s390_sie_enter`, `kvm_s390_sie_exit`, `kvm_s390_intercept_instruction`, `kvm_s390_intercept_prog`, `kvm_s390_handle_sigp`, `kvm_s390_handle_stsi`, and `kvm_s390_handle_operexc`.

## Control Flow
Like other trace headers, this file contributes instrumentation wrappers rather than primary logic. Callers execute a tracepoint at important boundaries, and the generated code snapshots VCPU state and operation-specific fields for later inspection.

## Dependencies
It depends on Linux tracepoints, s390 SIE symbolic decode tables, debug/disassembly symbolic maps, and the existence of `struct kvm_vcpu` with a live SIE block. The formatting helpers assume architecture-specific instruction and SIGP decode tables from included asm headers.

## Integration Points
`priv.c`, `sigp.c`, and common SIE entry/exit code are the main consumers. These tracepoints provide the observability layer for instruction-emulation paths described in the other researched KVM files.

## Risks
Incorrect symbolic decoding or mismatched trace arguments would make debugging difficult, especially for rare intercepts and privilege/emulation bugs. Because these traces encode PSW and instruction context, stale assumptions about SIE state layout would also be dangerous.

## Test/Build Signals
Build-time generation of trace events is the immediate signal. Runtime tracing on s390 KVM guests is the real validation path, particularly during intercept-heavy workloads or while debugging SIGP, STSI, and control-register emulation.
