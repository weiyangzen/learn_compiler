# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_global_subprogs.c

## Purpose
This file tests verifier behavior for global subprograms, especially argument tags, context arguments across program types, dynptr arguments, syscall ctx rules, tail calls, and returning from void globals. It is a broad contract test for interprocedural verification.

## Important APIs/Data Structures
It defines global data such as `arr`, `unkn_idx`, `stack`, `acc`, and a `BPF_MAP_TYPE_PROG_ARRAY` named `syscall_prog_array`. APIs include `bpf_get_stack`, `bpf_for`, `bpf_tail_call`, `bpf_get_prandom_u32`, `bpf_dynptr_from_xdp`, `bpf_dynptr_data`, and `bpf_dynptr_slice`.

## Control Flow
Early tests call chains of global functions and verify that unreachable unsupported calls remain guarded while unguarded calls fail. Later tests pass context pointers through tagged global subprograms for raw tracepoint, tracepoint, kprobe, perf, iterator, fentry/fexit/fmod_ret, LSM, struct_ops, syscall, and XDP dynptr contexts. Syscall-specific cases test array loops, tail calls, fixed/variable ctx offsets, and dynptr access.

## Dependencies
The file depends on `vmlinux.h`, BTF-enabled program sections, libbpf tracing macros, helper/kfunc prototypes, and verifier support for global function argument tags. It also depends on struct_ops and iterator context BTF.

## Integration Points
It integrates with many BPF program types and with the verifier harness through expected success/failure annotations. The prog-array map ties syscall ctx validation to tail-call helper argument rules.

## Risks
This is sensitive to interprocedural verifier changes, BTF tag interpretation, and context pointer modification rules. Adding program-type support for tagged ctx arguments or changing tail-call ctx acceptance can shift expected outcomes.

## Test/Build Signals
Expected signals are mixed: valid tagged ctx and dynptr flows should load, while invalid nullable, user memory, modified ctx, unsupported global calls, bad syscall tail-call ctx, and void-return cases should fail with verifier diagnostics.
