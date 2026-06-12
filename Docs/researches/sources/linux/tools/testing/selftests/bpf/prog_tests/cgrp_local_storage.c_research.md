# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgrp_local_storage.c

## Purpose
Tests cgroup local storage across cgroup v2 and cgroup v1 net_cls hierarchies, including tracepoint, cgroup attach, recursion, negative, iterator, and sleepable RCU cases.

## Important APIs/data structures
Uses multiple skeletons: `cgrp_ls_tp_btf`, `cgrp_ls_recursion`, `cgrp_ls_attach_cgroup`, `cgrp_ls_negative`, and `cgrp_ls_sleepable`. Shared mode state is passed through `is_cgroup1` and `target_hid`. `socket_cookie` records socket-derived values.

## Control flow
For cgroup v2, the test joins `/cgrp_local_storage`, records its ID, and runs subtests. For cgroup v1, it sets up classid, opens the hierarchy, computes hierarchy and cgroup IDs, then runs equivalent subtests. Subtests populate maps, attach trace/cgroup programs, trigger syscalls or socket traffic, and validate BSS counters or IDs.

## Dependencies
Requires cgroup v1 net_cls, cgroup v2, local-storage kfunc support, iterators, sleepable program semantics, and networking helpers.

## Integration points
Bridges local storage maps with tracepoints, cgroup socket hooks, iterators, and classid hierarchy lookup.

## Risks
Dual cgroup-version setup increases cleanup and environment sensitivity.

## Test/build signals
Expected signals include exact trace counts, cookie value match, successful cgroup ID reads, and expected load failure for no-RCU cgroup v2 programs.
