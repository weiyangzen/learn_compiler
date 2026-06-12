# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_ips.c

## Purpose
This file verifies raw instruction-pointer stack traces for several BPF attach mechanisms on x86_64. It checks that collected stack IPs resolve to expected kernel symbols for kprobe, kretprobe, kprobe-multi, raw tracepoint, fentry, and fexit paths.

## Important APIs/data structures
The file uses the `stacktrace_ips` skeleton, `check_stacktrace_ips()`, kallsyms helpers `load_kallsyms_local`, `ksym_search_local`, and `ksym_get_addr`, and BPF attach APIs for kprobe multi, raw tracepoint, kprobe, and tracing. `bpf_prog_get_info_by_fd` retrieves JITed program addresses for raw tracepoint validation.

## Control flow
On x86_64, each subtest loads the skeleton, skips if `CONFIG_UNWINDER_ORC` is unavailable, attaches the relevant BPF program, triggers `bpf_testmod` reads, loads kallsyms, and compares collected stack map entries to expected symbol addresses. Non-x86_64 builds skip the entire suite.

## Dependencies
Dependencies include x86_64, ORC unwinder configuration, `bpf_testmod`, kallsyms access, generated `stacktrace_ips` skeleton, and BPF tracing attach support.

## Integration points
The file ties BPF stack-map collection to kernel module test hooks and symbol resolution. It validates multiple front ends to the same stacktrace infrastructure.

## Risks
Architecture and unwinder dependencies are explicit. Kernel symbol names, call depth, or test module call chains can change and invalidate expected stack order. Kallsyms access must be available.

## Test/build signals
Passing signals are successful attach for each subtest, successful trigger of `bpf_testmod`, stack map lookup success, and exact symbol-address matches for the expected frames. Skip is expected on unsupported architecture or unwinder configuration.
