# Research: sources/linux/tools/testing/selftests/bpf/progs/tailcall_poke.c

## Purpose

This file is a BPF tail-call selftest. It defines a program-array jump table and one or more entry/classifier/tracing programs to validate direct or static tail-call behavior, including bpf-to-bpf subprogram interactions where present.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_tail_call_static`.
- Map definitions: `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.

## Control Flow

- The entry program executes initial accounting or register-clobber setup, then calls `bpf_tail_call`/`bpf_tail_call_static` through the `jmp_table` program array.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Runtime helper/kfunc dependencies: `bpf_tail_call_static`.
- Depends on program-array map setup by the harness so tail-call slots point at the intended BPF programs.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `?fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test1`.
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
