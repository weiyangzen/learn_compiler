# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/livepatch_trampoline.c

## Purpose
Tests that BPF fentry/fexit trampolines continue to work when their target function is livepatched. It loads the sample livepatch module, reads `/proc/cmdline`, and verifies both entry and exit probes fire regardless of attach order.

## Important APIs/data structures
Uses `livepatch_trampoline.skel.h`, `load_module()`, `unload_module()`, `bpf_program__attach()`, and BSS counters `fentry_hit`, `fexit_hit`, and `my_pid`. The livepatch enable path is `/sys/kernel/livepatch/livepatch_sample/enabled`.

## Control flow
`test_livepatch_trampoline()` skips when livepatch sysfs is absent, then attempts to load `livepatch-sample.ko` from `KBUILD_OUTPUT` or the kernel tree. If load fails due to stale state, it unloads once and retries. Two subtests run: default fentry-first skeleton attach and manual fexit-first attach. Each subtest reads `/proc/cmdline` and checks both hit counters.

## Dependencies
Requires `CONFIG_LIVEPATCH`, the sample livepatch module built at the expected path, test helpers for module load/unload, and the livepatch skeleton.

## Integration points
Bridges BPF tracing selftests with kernel livepatch infrastructure and module lifecycle helpers. The test also interacts with sysfs to disable the livepatch before unloading.

## Risks
Environment setup is fragile: missing sample modules, stale loaded modules, or permission failures cause skip or failure. The read path expects the livepatched `/proc/cmdline` behavior to produce a specific prefix.

## Test/build signals
Passing signals are successful module load, both subtests completing, and BSS counters showing exactly one fentry and one fexit hit in each attach-order variant.
