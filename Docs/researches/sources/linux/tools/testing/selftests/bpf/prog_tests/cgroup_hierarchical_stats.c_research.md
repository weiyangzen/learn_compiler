# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_hierarchical_stats.c

## Purpose
Tests hierarchical cgroup statistics aggregation through BPF rstat programs and cgroup iterators.

## Important APIs/data structures
Uses `cgroup_hierarchical_stats.skel.h`, a static cgroup hierarchy table, bpffs paths under `/sys/fs/bpf/attach_counters/`, cgroup iterator link info, pinned BPF links, and per-cgroup attach counters.

## Control flow
The test mounts or reuses bpffs, creates a cgroup tree, loads the skeleton, pins iterator links for each cgroup and root, attaches counter/flusher programs, forks processes into leaf cgroups, reads pinned iterator files, and verifies leaf counts and parent/root aggregation relationships.

## Dependencies
Depends on cgroup helpers, bpffs mount permissions, BPF rstat support, BPF iterator support, process forking, and pinned link cleanup.

## Integration points
Connects cgroup attach events, BPF rstat update/flush programs, and user-visible cgroup iter output.

## Risks
Mount cleanup logic is sensitive to whether bpffs was already mounted. Aggregation correctness depends on all child processes joining target leaf cgroups and on rstat flush behavior.

## Test/build signals
Pass signals are readable iterator files with expected format, nonzero counters, exact leaf count of three, parent sums equal child sums, and root counter greater than or equal to descendants.
