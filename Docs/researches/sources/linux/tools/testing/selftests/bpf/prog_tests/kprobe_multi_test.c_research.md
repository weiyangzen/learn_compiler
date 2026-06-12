# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kprobe_multi_test.c

## Purpose
Provides broad coverage for kprobe multi attach behavior, including skeleton attach, link-based attach, symbol and address attach APIs, sessions, cookies, override behavior, duplicate-symbol handling, sleepable probes, and benchmark-oriented attach paths.

## Important APIs/Data Structures
Uses `kprobe_multi.skel.h`, `kprobe_multi_empty.skel.h`, `kprobe_multi_override.skel.h`, `kprobe_multi_session.skel.h`, `kprobe_multi_session_cookie.skel.h`, `kprobe_multi_verifier.skel.h`, `kprobe_write_ctx.skel.h`, `kprobe_multi_sleepable.skel.h`, `struct bpf_kprobe_multi_opts`, `bpf_link_create`, `bpf_program__attach_kprobe_multi_opts`, and libbpf internal symbol helpers.

## Control Flow
The main entry runs a matrix of named subtests. Helpers trigger BPF test functions, attach probes by symbols, addresses, or patterns, validate BSS counters for kprobe and kretprobe paths, exercise expected attach failures, and run session/cookie variants. Bench helpers measure attach paths but still validate that links can be created and destroyed cleanly.

## Dependencies
Depends on kallsyms resolution, bpf_testmod symbols for module cases, fentry test symbols in the kernel, libbpf hashmap/internal helpers, and kernel support for kprobe multi and optional override/sleepable features.

## Integration Points
This is a central kprobe multi prog_tests driver. It integrates generated skeleton attachment APIs, raw link-create syscalls, module symbol resolution, and the selftest subtest dispatcher.

## Risks
Symbol availability and duplicate-symbol ordering can vary across kernel builds. Bench and module cases are sensitive to system load and test module availability. Expected failures must be kept aligned with verifier and attach API semantics.

## Test/Build Signals
Subtests include `skel_api`, `link_api_addrs`, `link_api_syms`, `attach_api_pattern`, `attach_api_addrs`, `attach_api_syms`, `attach_api_fails`, `attach_override`, `override`, `session`, `session_cookie`, `unique_match`, `attach_write_ctx`, and `dup_sym`. Passing signals are successful attaches, expected attach failures, test-run retval zero, and BSS counters for all target probes equal to one.
