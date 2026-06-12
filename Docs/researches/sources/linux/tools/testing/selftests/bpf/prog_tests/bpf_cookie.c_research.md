# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_cookie.c

## Purpose

`bpf_cookie.c` validates BPF link cookie propagation across many attachment types. It covers kprobe/kretprobe, multi-kprobe, uprobe/uretprobe, multi-uprobe, tracepoint, perf event, trampoline links, LSM links, raw tracepoints, and tp_btf attachment APIs.

## Important APIs and Data Structures

The file uses `test_bpf_cookie.skel.h`, `kprobe_multi.skel.h`, and `uprobe_multi.skel.h`. It exercises option structs including `bpf_kprobe_opts`, `bpf_kprobe_multi_opts`, `bpf_uprobe_opts`, `bpf_uprobe_multi_opts`, `bpf_tracepoint_opts`, `bpf_perf_event_opts`, `bpf_link_create_opts`, `bpf_raw_tp_opts`, and `bpf_trace_opts`. Verification helpers inspect `bpf_link_info` cookie fields for tracing and raw tracepoint links.

## Control flow

`test_bpf_cookie()` opens and loads the main skeleton and runs subtests. Each subtest attaches one or more programs with distinct cookie values, triggers the attach point through sleeps, function calls, syscalls, perf-event CPU burn, test-run trampolines, or `stack_mprotect()`, and checks that BPF-side BSS result bitmasks match the attached cookies. Multi-attach subtests use arrays of symbols/addresses and cookie arrays.

## Dependencies

The test depends on libbpf attach APIs, kallsyms/test module availability for multi-kprobe cases, uprobe target functions, perf events, pthread affinity helpers, LSM hook availability, raw tracepoint support, and generated skeletons. It also uses `network_helpers.h` for affinity-related helpers.

## Integration points

This is a cross-cutting kernel/libbpf integration test for the `bpf_cookie` field. It verifies both high-level attach wrappers and lower-level `bpf_link_create()`/raw tracepoint APIs, including link-info introspection.

## Risks

Coverage spans many kernel features, so unsupported attach types can fail for environmental reasons. Cookie assertions are exact bitmasks; missing one attachment or failing to detach/reorder tracepoints can surface as wrong aggregate values. Multi-probe paths depend on symbol availability and module state.

## Test and Build Signals

Passing signals are successful link creation, expected BSS cookie aggregates for each attach type, correct cookie values from `bpf_link_get_info_by_fd()`, and no stale links after cleanup. Failures typically point to attach API regressions or cookie propagation loss.
