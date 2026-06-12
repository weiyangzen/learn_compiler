# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_kptr.c

## Purpose
Tests kptr reference tracking in maps and local storage, including release through map update/delete, deferred map free, and explicit RCU synchronization. It also runs verifier-failure coverage for map kptr misuse.

## Important APIs/data structures
Uses `map_kptr.skel.h`, `map_kptr_fail.skel.h`, and `rcu_tasks_trace_gp.skel.h`. Key helpers are `bpf_prog_test_run_opts`, `bpf_map__update_elem`, `bpf_map__delete_elem`, `kern_sync_rcu_tasks_trace()`, `kern_sync_rcu()`, and BSS/data fields `ref` and `num_of_refs`.

## Control flow
`serial_test_map_kptr()` first runs failure tests, loads the RCU helper skeleton, then executes the success-map subtest in phases. `test_map_kptr_success(true)` validates reference programs without host deletions. After RCU grace periods and `wait_for_map_release()`, `test_map_kptr_success(false)` mutates/deletes several map types and decrements expected refs before checking BPF count behavior. A final true run observes synchronous delete behavior.

## Dependencies
Requires kptr/refcount map support, RCU tasks trace helper program, packet fixtures, and generated skeletons.

## Integration points
Targets BPF map kptr lifetime with array, percpu array, hash, percpu hash, malloc-backed hash, LRU hash, and local-storage maps.

## Risks
Reference release depends on RCU and deferred map free timing; the test actively waits and syncs to make that deterministic. Failures may indicate real leaks or ordering regressions.

## Test/build signals
Passing signals include all failure skeleton expectations, zero retval from reference programs, successful map updates/deletes, RCU sync completion, and `num_of_refs == 2` when waiting for release.
