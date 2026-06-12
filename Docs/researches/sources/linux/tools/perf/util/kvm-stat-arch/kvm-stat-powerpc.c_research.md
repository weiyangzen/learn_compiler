# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-powerpc.c

## Purpose
Implements PowerPC Book3S HV KVM stat setup, VM-exit and hypercall event ops, and architecture-specific default event selection.

## Important APIs/Data Structures
Defines exit and hcall reason tables from Book3S headers, Book3S HV tracepoint names, dynamic `__kvm_events_tp`, `vmexit` and `hcall` event ops, tracepoint availability probing, and default-event helper `__kvm_add_default_arch_event_powerpc()`.

## Control Flow
Setup probes all Book3S HV tracepoints with `parse_events`; if present, it fills the tracepoint array and installs HV exit reasons. VM-exit timing uses generic exit begin/end. Hypercall timing begins on hcall enter with key `req`, ends on hcall exit, and decodes through the hcall table. Default-event injection adds `trace_imc/trace_cycles/` when the user did not specify an event and that PMU event exists.

## Dependencies
Depends on perf parse-events, evlist, PMU discovery, subcmd parse-options, and Book3S HV exit/hcall mapping headers.

## Integration Points
Selected by generic `EM_PPC`/`EM_PPC64` dispatch for setup, ISA init, tracepoints, event ops, skip events, and default event arguments.

## Risks
Only Book3S HV is supported; missing tracepoints make setup fail. `ppc__setup_kvm_tp()` allocates an evlist for probing and does not visibly free it in this file. Default-event insertion allocates duplicated strings into argv and relies on caller ownership. Unsupported PMU default event returns failure if no user event was supplied.

## Test/Build Signals
Build requires PowerPC tracepoint names and parse-events support. Runtime signals are successful tracepoint probing, `exit_reasons_isa = HV`, `vmexit` and `hcall` report modes, and automatic `trace_imc/trace_cycles/` use when appropriate.
