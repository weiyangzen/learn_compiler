# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kprobe_multi_testmod_test.c

## Purpose
Tests kprobe multi attachment against symbols exported by the BPF test module, using both symbol-name and address-based attach options.

## Important APIs/Data Structures
Uses `kprobe_multi.skel.h`, `trace_helpers.h`, `bpf/libbpf_internal.h`, `struct bpf_kprobe_multi_opts`, `bpf_program__attach_kprobe_multi_opts`, and local kallsyms helpers to resolve `bpf_testmod_fentry_test*` targets.

## Control Flow
The serial entry runs symbol and address subtests. Each subtest loads the kprobe multi skeleton, resolves module targets, attaches the probe set, triggers `trigger_module_test_read(1)`, and checks BSS counters for kprobe and kretprobe handlers.

## Dependencies
Depends on bpf_testmod being loaded and exposing the expected fentry test symbols. It also relies on kallsyms access for address resolution and kernel kprobe multi support for module text.

## Integration Points
Integrates module symbol resolution from trace helpers with libbpf's multi-kprobe attach API. The file complements the broader kernel-symbol kprobe multi test by focusing on test-module targets.

## Risks
Missing or unloaded bpf_testmod will prevent the semantic checks. Address-based attach is sensitive to symbol lookup accuracy and module reloads.

## Test/Build Signals
Subtests are `testmod_attach_api_syms` and `testmod_attach_api_addrs`. Passing requires nonzero resolved addresses, successful skeleton load, module trigger success, and all six kprobe/kretprobe module result counters equal to one.
