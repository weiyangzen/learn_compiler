# Research: sources/linux/tools/testing/selftests/bpf/progs/tailcall_fail.c

## Purpose

This file is a BPF tail-call selftest. It defines a program-array jump table and one or more entry/classifier/tracing programs to validate direct or static tail-call behavior, including bpf-to-bpf subprogram interactions where present.

## Important APIs/Data Structures

- Functions/program labels: `__msg`.
- BPF helpers/kfunc calls: `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_spin_lock`, `bpf_tail_call_static`, `bpf_guard_preempt`, `bpf_obj_new`.
- Map definitions: `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.
- External kfunc symbols: `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.
- Important structs/types referenced or declared include `bpf_spin_lock`, `__sk_buff`, `foo`.
- Compile-time configuration/macros visible in the file include `private`.

## Control Flow

- The entry program executes initial accounting or register-clobber setup, then calls `bpf_tail_call`/`bpf_tail_call_static` through the `jmp_table` program array.
- Negative cases intentionally combine tail calls with disallowed state, such as locks, RCU regions, preempt guards, or unreleased allocated objects, to trigger verifier diagnostics.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`, `bpf_experimental.h`.
- Runtime helper/kfunc dependencies: `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_spin_lock`, `bpf_tail_call_static`, `bpf_guard_preempt`, `bpf_obj_new`.
- Depends on program-array map setup by the harness so tail-call slots point at the intended BPF programs.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `?tc`, `license`.
- User-space tests can configure or inspect map state through `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.
- Integrates with tail-call harness code that populates `jmp_table` and checks entry-program return values, counters, or verifier errors.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Tail calls depend on harness-populated program-array slots; an empty slot changes control flow into the fall-through path.
- Static tail-call patching and bpf-to-bpf call frames are JIT/verifier sensitive, especially with hierarchy or tracing attachments.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime signal: return values, counters, and tail-call fall-through behavior reveal whether the jump table and static tail-call patching worked.
