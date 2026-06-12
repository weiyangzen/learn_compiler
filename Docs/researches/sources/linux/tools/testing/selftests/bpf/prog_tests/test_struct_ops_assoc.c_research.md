# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_assoc.c

## Purpose
This file validates explicit association of BPF programs with struct_ops maps, reuse across maps, and struct_ops invocation from timers with and without user references.

## Important APIs/data structures
It uses `struct_ops_assoc`, `struct_ops_assoc_reuse`, and `struct_ops_assoc_in_timer` skeletons. Key APIs are `bpf_program__assoc_struct_ops()`, `struct_ops_*__attach()`, `bpf_map__attach_struct_ops()`, and `bpf_prog_test_run_opts()`. BSS fields track `test_err_*`, `timer_cb_run`, and `timer_test_1_ret`.

## Control flow
Four subtests cover explicit association rules, reuse of syscall programs for separate maps, timer callback execution while the map is still referenced, and timer callback behavior after detaching/closing user references. Runtime triggers include `sys_gettid()` for tracing paths and direct prog test-run for syscall programs.

## Dependencies
Dependencies include generated struct_ops skeletons, kernel struct_ops support, timer/kfunc support in the BPF programs, and libbpf association APIs.

## Integration points
The file exercises libbpf's explicit program-to-struct_ops-map association API and kernel lifetime handling for struct_ops callbacks invoked from BPF timers.

## Risks
The no-user-reference timer case closes program/map fds intentionally; lifetime bugs can produce hangs waiting for `timer_cb_run`. Association errors are expected for some invalid combinations.

## Test/build signals
Pass requires expected association successes/failures, successful attachments, zero BSS error fields, timer callback observation, and return values `1234` or `-1` for referenced/unreferenced cases.
