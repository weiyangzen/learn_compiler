# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-arm64.c

## Purpose
Implements arm64-specific perf kvm stat event registration and exit-key decoding.

## Important APIs/Data Structures
Creates `arm64_exit_reasons` and `arm64_trap_exit_reasons`, exposes tracepoints `kvm:kvm_entry` and `kvm:kvm_exit`, and registers a single `vmexit` `kvm_events_ops`. `event_get_key()` reads `ret`, switches to `esr_ec` for trap exceptions, and chooses the proper decode table.

## Control Flow
A VM-exit timing interval begins on `kvm:kvm_entry` and ends on `kvm:kvm_exit` for this arch implementation. At the end event, the key is extracted and later decoded by generic `exit_event_decode_key()`.

## Dependencies
Depends on perf evsel sample-field extraction, `kvm-stat.h`, and `arm64_exception_types.h`.

## Integration Points
Selected by the generic dispatcher for `EM_AARCH64` via `__cpu_isa_init_arm64()`, `__kvm_events_tp_arm64()`, and `__kvm_reg_events_ops_arm64()`.

## Risks
Tracepoint field-name changes (`ret`, `esr_ec`) would break key extraction. Begin/end orientation differs from some generic expectations, so event ordering must match arm64 tracepoint semantics. Missing trap classes decode as unknown.

## Test/Build Signals
Build requires libtraceevent-enabled KVM stat code. Runtime signals are available arm64 KVM tracepoints and `exit_reasons_isa = arm64`, with trap exits decoded by ESR class names.
