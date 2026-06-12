# Research: sources/linux/arch/x86/kvm/trace.h

## Purpose
`trace.h` defines KVM’s x86 tracepoints, including generic VM entry, hypercall, I/O, MMIO, CPUID, and many other observability hooks. For the SVM subset, it matters because `svm.c` emits several of these events from hot paths, and this header determines what data is captured and how it is formatted for tracing.

## Important APIs and data structures
- `TRACE_EVENT(kvm_entry, ...)`: records guest-mode entry with vCPU ID, RIP, whether KVM forced an immediate exit, and architecture-specific entry interrupt metadata obtained through `kvm_x86_call(get_entry_info)`.
- `tracing_kvm_rip_read(vcpu)`: when tracepoints are being instantiated, this helper avoids reading RIP for protected guest state and otherwise delegates to `kvm_rip_read()`.
- `TRACE_EVENT(kvm_hypercall, ...)`, `TRACE_EVENT(kvm_hv_hypercall, ...)`, and `TRACE_EVENT(kvm_hv_hypercall_done, ...)`: capture generic and Hyper-V-specific hypercall arguments/results.
- `TRACE_EVENT(kvm_xen_hypercall, ...)`: traces Xen hypercalls with CPL and up to six arguments.
- `TRACE_EVENT(kvm_pio, ...)`: captures port-I/O direction, port, size, count, and the first value transferred.
- `TRACE_EVENT(kvm_fast_mmio, ...)`: records GPA-based fast MMIO exits.
- `TRACE_EVENT(kvm_cpuid, ...)`: captures CPUID leaf/index, returned registers, and whether the result came from a known entry or required max-basic fallback.
- The file also defines constants such as `KVM_PIO_IN` / `KVM_PIO_OUT` used by trace producers.

## Control flow
- This header is included in KVM x86 code; `TRACE_EVENT` macros expand into tracepoint definitions when `CREATE_TRACE_POINTS` is set and into declarations otherwise.
- Runtime producers such as `svm.c` call trace helpers like `trace_kvm_entry()`, `trace_kvm_inj_virq()`, `trace_kvm_nested_vmexit()`, and `trace_kvm_apicv_accept_irq()`; those helpers are generated from this tracing infrastructure or associated trace headers.
- For `kvm_entry`, the tracepoint consults the active x86 backend through `kvm_x86_call(get_entry_info)`, which means SVM contributes data by implementing `svm_get_entry_info()` in `svm.c`.
- Data formatting is embedded in each `TP_printk`, defining how trace consumers will see the event in ftrace or tracefs output.

## Dependencies
- Kernel tracing infrastructure from `linux/tracepoint.h`.
- Architecture headers for VMX/SVM constants and timing structures: `asm/vmx.h`, `asm/svm.h`, `asm/clocksource.h`, and `asm/pvclock-abi.h`.
- Generic KVM x86 helpers such as `kvm_rip_read()` and the `kvm_x86_call()` dispatch layer.

## Integration points
- `svm.c` integrates directly by emitting `trace_kvm_entry()` before guest entry and by implementing the backend callback used to populate entry interrupt information.
- Because the header is shared by KVM x86 backends, it acts as a contract between generic tracing and backend-specific accessors such as SVM’s `get_entry_info`.
- Hyper-V- and Xen-related tracepoints connect to the same virtualization stack that SVM can participate in when running enlightened or paravirtualized guests.

## Risks
- Tracepoints in hot paths must avoid unsafe operations. `tracing_kvm_rip_read()` explicitly guards protected guest state, which shows that instrumentation can create confidentiality or faulting risks if not carefully written.
- Event schemas are effectively stable interfaces for observability tooling; changing field meaning or formatting can break existing tracing workflows.
- Some tracepoints dereference data pointers (`kvm_pio` reads `data` according to size). Producers must ensure the buffer is valid and sized consistently with the trace event.

## Test/build signals
- Build-time signal is strong because trace headers are macro-heavy and widely included; syntax or type mismatches usually fail compilation.
- Runtime signal is practical: enabling KVM tracepoints in tracefs/ftrace should show events such as `kvm_entry` with SVM-provided entry metadata when SVM guests run.
- The protected-state RIP guard in `tracing_kvm_rip_read()` is an explicit correctness signal that tracing was designed to coexist with confidential guest modes.
