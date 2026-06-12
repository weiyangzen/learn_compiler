# Research: sources/linux/arch/riscv/kvm/trace.h

## Purpose
Declares RISC-V KVM tracepoints for guest entry and exit, exposing key PC and trap CSR state to ftrace/perf tracing infrastructure.

## Important APIs/Data Structures
- `TRACE_EVENT(kvm_entry, ...)`: records guest `sepc`.
- `TRACE_EVENT(kvm_exit, ...)`: records `sepc`, `scause`, `stval`, `htval`, and `htinst`.
- `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE` plus `#include <trace/define_trace.h>` complete the tracepoint generation pattern.

## Control Flow
- This header defines metadata only; `vcpu.c` enables code generation by defining `CREATE_TRACE_POINTS` before including it.
- At runtime, `trace_kvm_entry()` and `trace_kvm_exit()` calls in the VCPU run loop populate the event fields.

## Dependencies
- Standard Linux tracepoint framework.
- Data producers in `vcpu.c` and `vcpu_exit.c` provide the VCPU/trap state.

## Integration Points
- Gives observability for the core guest run loop without changing functional behavior.
- The tracepoint names use the generic `kvm` trace system and fit into existing tracing tooling.

## Risks
- The entry printk format string uses a fixed-width hex format; formatting mismatches are low risk but can affect trace readability.
- As a generated-trace header, include-order mistakes elsewhere could break build generation.

## Test/Build Signals
- Build success depends on trace generation working with `CREATE_TRACE_POINTS` in `vcpu.c`.
- Runtime validation is trace emission during guest entry/exit.
