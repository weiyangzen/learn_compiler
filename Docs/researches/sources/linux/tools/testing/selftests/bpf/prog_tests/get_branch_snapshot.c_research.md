# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/get_branch_snapshot.c

## Purpose
Tests branch snapshot collection through perf LBR support and a BPF program attached around `bpf_testmod_loop_test`.

## Important APIs/Data Structures
Uses `get_branch_snapshot.skel.h`, per-CPU perf event FDs, `PERF_SAMPLE_BRANCH_STACK`, `PERF_SAMPLE_BRANCH_KERNEL|USER|ANY`, `kallsyms_find()`, and BSS fields for address range, entry counts, hits, and wasted entries.

## Control Flow
The serial test skips under hypervisors, opens hardware CPU-cycle perf events for possible CPUs, loads the skeleton, sets an approximate module function address range, attaches, triggers the module read path, and validates branch snapshot quality.

## Dependencies
Requires hardware LBR/branch stack support, available perf events, `bpf_testmod_loop_test` symbol, module trigger helper, and no hypervisor flag in `/proc/cpuinfo`.

## Integration Points
Links perf branch sampling, kallsyms module lookup, BPF branch snapshot helper behavior, and test module execution.

## Risks
Hardware and virtualization support dominate reliability. The high address is guessed as low plus 128 bytes, so symbol layout changes can affect hit detection. Too few LBR entries cause a skip.

## Test/Build Signals
Passing signals include perf event creation, skeleton attach, at least 16 entries, more than six hits in the target range, and fewer than ten wasted entries.
