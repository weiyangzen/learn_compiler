# Research: sources/linux/tools/testing/selftests/bpf/test_maps.c

## Purpose
This standalone test suite exercises core eBPF map behavior across hash, per-CPU hash, array, per-CPU array, devmap, queue, stack, sockmap, map-in-map, large maps, read-only/write-only flags, parallel updates/deletes, and reuseport sockarray maps.

## Important APIs/Data Structures
Global `map_opts` carries map flags for normal and `BPF_F_NO_PREALLOC` passes, and `skips` counts unsupported cases. The file defines many focused tests, a `CHECK` macro via `test_maps.h`, retry helpers `map_update_retriable()` and `map_delete_retriable()`, and a fork helper `__run_parallel()`. Sockmap tests use external BPF objects named by `SOCKMAP_*_PROG`; map-in-map tests use `MAPINMAP_PROG` and `MAPINMAP_INVALID_PROG`.

## Control Flow
`main()` seeds randomness, enables strict libbpf mode, runs `run_all_tests()` once with no map flags and once with `BPF_F_NO_PREALLOC`, then invokes extra tests included through `<map_tests/tests.h>`. `run_all_tests()` covers basic map operation semantics, stress/parallel cases, access flags, queue/stack behavior, reuseport sockarray behavior, and map-in-map cleanup. Many tests create maps, assert expected errno for invalid operations, verify iteration, and close descriptors.

## Dependencies
It depends on libbpf, Linux BPF headers, socket APIs, fork/wait, networking headers, `bpf_util.h`, `test_maps.h`, `testing_helpers.h`, external BPF object files, and generated `map_tests/tests.h`.

## Integration Points
The file is a broad regression suite for BPF map syscall semantics and selected program-attachment paths. It bridges user-space map operations, socket state, loaded BPF programs, and kernel map implementations.

## Risks
The test is resource-intensive: it forks many workers, creates large maps, opens sockets, and depends on local port availability. Some unsupported map types are skipped through probing, while other environment failures abort. `assert()` is central to correctness, so build flags must keep assertions enabled.

## Test/Build Signals
Success ends with `test_maps: OK, <n> SKIPPED`. Failures typically abort via `assert()`, `CHECK`, or explicit `exit(1)`, often after printing the failing operation and errno.
