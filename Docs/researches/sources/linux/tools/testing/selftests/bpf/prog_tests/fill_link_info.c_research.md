# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fill_link_info.c

## Purpose
Validates that `bpf_link_get_info_by_fd()` fills correct metadata for perf-event, kprobe-multi, and uprobe-multi links, including names, addresses, offsets, cookies, counts, and error handling for bad user buffers.

## Important APIs/Data Structures
Uses `struct bpf_link_info`, `bpf_program__attach_kprobe_opts()`, `bpf_program__attach_tracepoint_opts()`, `bpf_program__attach_perf_event_opts()`, `bpf_program__attach_uprobe_opts()`, `bpf_program__attach_kprobe_multi_opts()`, and link FDs from `bpf_link__fd()`. Constants describe the sched tracepoint, `bpf_fentry_test*` kernel symbols, `/proc/self/exe`, and `PERF_EVENT_COOKIE`.

## Control Flow
The top-level test opens/loads the skeleton, resolves symbols, then runs attach-specific helpers. Each helper attaches a link, queries info once or twice when a caller-provided string/array buffer is required, asserts expected fields, then destroys the link. Negative helpers intentionally pass invalid pointers, undersized arrays, or inconsistent counts.

## Dependencies
Depends on libbpf, `test_progs.h`, `trace_helpers.h`, kernel perf-event link support, kallsyms symbol resolution, uprobe ELF offset resolution, and generated `test_fill_link_info.skel.h`.

## Integration Points
Exercises the selftest harness assertions, libbpf attach APIs, BPF link introspection UAPI, perf events, kprobe/kretprobe, tracepoints, uprobes/uretprobes, and multi-attach link types.

## Risks
Kernel address visibility may be limited by `kptr_restrict` or symbol limits, so address checks are conditional. Architecture-specific probe entry offsets are adjusted for x86 IBT and PPC64 ftrace behavior. Buffer-fill paths are sensitive to UAPI layout changes.

## Test/Build Signals
Passing signals include successful skeleton load, successful attaches, exact `bpf_link_info` field matches, expected `-EINVAL`, `-EFAULT`, and `-ENOSPC` failures for invalid user buffers, and clean link teardown.
