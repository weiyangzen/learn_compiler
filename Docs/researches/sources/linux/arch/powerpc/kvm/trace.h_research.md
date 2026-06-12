# Research: sources/linux/arch/powerpc/kvm/trace.h

## Purpose
Defines generic PowerPC KVM tracepoints shared by the architecture layer for instruction emulation, shadow/guest TLB activity, and pending-request checks.

## Important APIs/Data Structures
Trace events defined here are `kvm_ppc_instr`, `kvm_stlb_inval`, `kvm_stlb_write`, `kvm_gtlb_write`, and `kvm_check_requests`. Each event declares its payload fields with `TP_STRUCT__entry` and a formatted printk-style decoder with `TP_printk`.

## Control Flow
This header is included with `CREATE_TRACE_POINTS` from `powerpc.c`, which causes the tracepoint definitions to materialize into code. Other files call the generated `trace_kvm_*` helpers at runtime, for example instruction emulation and request-processing paths.

## Dependencies
Depends on `linux/tracepoint.h` and the standard trace generation pattern using `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>`.

## Integration Points
`emulate.c`, `emulate_loadstore.c`, and `powerpc.c` use these tracepoints directly, while `powerpc.c` also exports the `kvm_ppc_instr` tracepoint symbol. This header is the generic counterpart to the more specialized trace headers for BookE and Book3S modes.

## Risks
Trace headers are compile-time metaprogramming, so include-order mistakes or multiple-definition issues are the main risk. Payload schemas also become part of tooling expectations; changing fields or formats can break existing tracing consumers.

## Test/Build Signals
Build signals are successful trace code generation and the exported `kvm_ppc_instr` symbol from `powerpc.c`. Runtime validation is straightforward with ftrace/perf: instruction emulation, TLB activity, and request handling should emit the expected events.
