# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tailcalls.c

## Purpose
This file is the broad selftest harness for BPF tail calls. It validates prog-array patching, direct versus indirect jumps, tail-call limit accounting, bpf2bpf interactions, tracing with fentry/fexit, hierarchy cases, map update races, freplace restrictions, negative verifier tests, and sleepable tail-call compatibility.

## Important APIs/data structures
The harness uses many BPF objects and skeletons, including `tailcall*.bpf.o`, `tailcall_poke`, hierarchy skeletons, `tailcall_freplace`, `tc_bpf2bpf`, `tailcall_fail`, and `tailcall_sleepable`. Important APIs are `bpf_prog_test_load`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_prog_test_run_opts`, `bpf_program__set_attach_target`, `bpf_program__attach_trace`, `bpf_program__attach_freplace`, map pinning, and uprobe attach options.

## Control flow
Early tests populate prog-array slots, run an entry program, delete or replace slots, and validate return values. Shared helpers such as `test_tailcall_count()` and `test_tailcall_hierarchy_count()` check tail-call counter values with optional fentry/fexit tracing. bpf2bpf tests validate stack use and counter preservation across subprogram calls. `test_tailcall_poke()` pins a prog array and updates it from a thread while repeatedly loading another object. freplace tests assert map-update or attach failures in forbidden combinations. `test_tailcall_sleepable()` verifies sleepable-to-sleepable tail calls and rejects mixed sleepable/non-sleepable map sharing. `test_tailcalls()` dispatches the complete suite.

## Dependencies
Dependencies include many compiled BPF objects, generated skeleton headers, libbpf tracing/freplace/uprobe support, bpffs path `/sys/fs/bpf/jmp_table`, packet fixture `pkt_v4`, pthreads, and architecture/kernel support for tested attach types.

## Integration points
The file integrates prog-array runtime mutation with BPF JIT patching, BPF subprogram calls, tracing attach APIs, freplace extension rules, and sleepable program semantics. It is a major regression surface for tail-call verifier and JIT behavior.

## Risks
The suite is large and sensitive to object names, map names, BSS layouts, and exact counter constants such as 33, 34, and 68. Pinned map cleanup must happen even after race tests. Concurrent prog-array updates are intentionally racy. Some cases depend on support for tracing or sleepable uprobes.

## Test/build signals
Passing signals include expected entry return values as prog-array slots are added/deleted, expected tail-call count values, successful fentry/fexit count observations, successful load under concurrent poke updates, expected freplace and negative-test failures, and `executed == 1` for sleepable tail call.
