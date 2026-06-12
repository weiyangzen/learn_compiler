# Research: sources/linux/tools/perf/util/kvm-stat.c

## Purpose
Provides architecture-neutral KVM stat helpers and dispatchers for tracepoint names, exit-key decoding, registered event ops, skip lists, ISA setup, and default event selection.

## Important APIs/Data Structures
Defines generic callbacks `kvm_exit_event()`, `exit_event_get_key()`, `exit_event_begin()`, `kvm_entry_event()`, `exit_event_end()`, and `exit_event_decode_key()`. Dispatch functions include `setup_kvm_events_tp()`, `cpu_isa_init()`, `vcpu_id_str()`, `kvm_exit_reason()`, `kvm_entry_trace()`, `kvm_exit_trace()`, `kvm_events_tp()`, `kvm_reg_events_ops()`, `kvm_skip_events()`, and `kvm_add_default_arch_event()`.

## Control Flow
Generic exit begin matches the architecture's exit tracepoint and extracts the architecture's exit reason field; generic end matches the entry tracepoint. Decode searches the active exit-reason table and falls back to `UNKNOWN`. All public dispatchers switch on ELF `e_machine` and call architecture-specific hooks.

## Dependencies
Depends on perf evsel sample-field helpers, `kvm-stat.h`, dwarf/ELF machine constants, and per-architecture hook implementations compiled when libtraceevent is available.

## Integration Points
Used by higher-level `perf kvm stat` command code to remain architecture independent. Architecture files register their event categories and tracepoint lists through the hooks dispatched here.

## Risks
Unsupported or misdetected `e_machine` values return errors or NULLs that callers must handle. Unknown exit reasons produce user-visible errors. Field-name functions are hard-coded per architecture and must track kernel tracepoint ABI.

## Test/Build Signals
Build signal is successful link against all enabled architecture hook files. Runtime tests should cover each supported `e_machine`, unsupported host handling, exit reason decoding, event op lookup, skip-list lookup, and default event mutation for PowerPC/x86.
