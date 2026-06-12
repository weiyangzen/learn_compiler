# Research: sources/linux/arch/loongarch/kvm/trace.h

## Purpose
This header defines the LoongArch-specific KVM tracepoints used to observe guest transitions, exits, auxiliary state save/restore, IOCSR activity, and VPID changes.

## Important APIs/Data Structures
It declares the event classes `kvm_transition` and `kvm_exit`, and trace events such as `kvm_enter`, `kvm_reenter`, `kvm_out`, `kvm_exit_gspr`, `kvm_aux`, `kvm_iocsr`, and `kvm_vpid_change`. The tracepoints read fields from `struct kvm_vcpu` and encode symbolic enums for exit types and auxiliary-unit operations.

## Control Flow
There is no runtime logic beyond tracepoint expansion, but the header defines how callers in `exit.c`, `vcpu.c`, and `main.c` serialize their state into the tracing subsystem. IOCSR tracing also copies up to eight bytes of payload into the event record when data is available.

## Dependencies
It depends on `<linux/tracepoint.h>`, LoongArch CSR constants, and the generic trace-event generation machinery. `vcpu.c` defines `CREATE_TRACE_POINTS` before including this header to instantiate the tracepoints.

## Integration Points
This header is included by KVM runtime files that emit trace events. It is the observability contract for tools using ftrace/perf to inspect LoongArch KVM behavior.

## Risks
Tracepoint field layouts become part of external tooling expectations, so changing them is an ABI-like event for tracing users. Because some tracepoints copy raw values from live vCPU state, stale or incorrectly updated state fields elsewhere can mislead debugging.

## Test/Build Signals
Build success requires trace generation to succeed with the chosen include path definitions. Runtime validation is availability of the expected `kvm:*` tracepoints and sensible event payloads during guest entry/exit and IOCSR operations.
