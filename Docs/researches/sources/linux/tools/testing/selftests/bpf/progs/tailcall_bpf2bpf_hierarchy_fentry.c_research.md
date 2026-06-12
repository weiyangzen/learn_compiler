# Research: sources/linux/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy_fentry.c

## Purpose

This file is a BPF tail-call selftest. It defines a program-array jump table and one or more entry/classifier/tracing programs to validate direct or static tail-call behavior, including bpf-to-bpf subprogram interactions where present.

## Important APIs/Data Structures

- Functions/program labels: `subprog_tail`, `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_tail_call_static`.
- Map definitions: `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.
- Important structs/types referenced or declared include `sk_buff`.

## Control Flow

- The entry program executes initial accounting or register-clobber setup, then calls `bpf_tail_call`/`bpf_tail_call_static` through the `jmp_table` program array.
- For bpf-to-bpf variants, the tail-call helper is reached through one or more subprogram calls, so the verifier must preserve tail-call eligibility across call frames.
- Hierarchy variants arrange subprograms and tail-call targets in layers, validating return-value propagation and static tail-call patching through nested call graphs.
- Tracing variants attach to a named subprogram and observe or initiate tail-call behavior from fentry/fexit context rather than a TC classifier entry alone.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_test_utils.h`.
- Runtime helper/kfunc dependencies: `bpf_tail_call_static`.
- Depends on program-array map setup by the harness so tail-call slots point at the intended BPF programs.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `fentry/dummy`, `license`.
- User-space tests can configure or inspect map state through `jmp_table (BPF_MAP_TYPE_PROG_ARRAY)`.
- Integrates with tail-call harness code that populates `jmp_table` and checks entry-program return values, counters, or verifier errors.

## Risks

- Tail calls depend on harness-populated program-array slots; an empty slot changes control flow into the fall-through path.
- Static tail-call patching and bpf-to-bpf call frames are JIT/verifier sensitive, especially with hierarchy or tracing attachments.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: return values, counters, and tail-call fall-through behavior reveal whether the jump table and static tail-call patching worked.
