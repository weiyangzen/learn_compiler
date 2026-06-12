# Research: sources/linux/arch/s390/kvm/trace-s390.h

## Purpose
This header defines KVM s390 tracepoints for VM/VCPU lifecycle, interrupt injection and delivery, reset requests, stop requests, CSS/IBS/AIS mode changes, suppressed adapter interrupts, and gmap notifier callbacks.

## Important APIs/Data Structures
The important artifacts are the `TRACE_EVENT` definitions such as `kvm_s390_create_vm`, `kvm_s390_create_vcpu`, `kvm_s390_inject_vm`, `kvm_s390_inject_vcpu`, `kvm_s390_deliver_interrupt`, `kvm_s390_modify_ais_mode`, and `kvm_s390_gmap_notifier`. The local `kvm_s390_int_type` symbolic table and `get_irq_name()` macro shape how interrupt types render in trace output.

## Control Flow
This file does not own runtime control flow; it generates tracepoint metadata and inline wrappers that other code calls. When enabled, each tracepoint captures selected arguments into a stable event record and formats them for tracing backends.

## Dependencies
It depends on Linux tracepoint infrastructure, KVM interrupt type constants, and the trace code generation pattern using `TRACE_SYSTEM`, `TRACE_INCLUDE_PATH`, and `trace/define_trace.h`. Event fields also depend on visible definitions of KVM s390 interrupt encodings.

## Integration Points
Call sites live across the s390 KVM implementation, especially interrupt injection/delivery code, VM/VCPU creation/destruction, PCI/AIS support, and gmap notifier handling. The file complements `trace.h`, which focuses more on instruction/intercept-level events.

## Risks
The main risk is observability drift: if event fields or symbolic mappings stop matching the real interrupt semantics, traces become misleading. Since tracepoints are ABI-like for tooling, field changes must be deliberate.

## Test/Build Signals
Successful tracepoint code generation during KVM s390 builds is the direct build signal. Runtime validation comes from ftrace/perf/tracefs output showing correct event names, argument capture, and symbolic interrupt decoding.
