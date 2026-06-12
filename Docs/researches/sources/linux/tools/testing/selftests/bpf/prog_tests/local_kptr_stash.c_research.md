# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/local_kptr_stash.c

## Purpose
Covers local kptr stash and unstash behavior for BPF object references, including rb-node storage, plain values, local roots, refcount acquisition, and verifier-failure cases.

## Important APIs/data structures
Uses `local_kptr_stash.skel.h` and `local_kptr_stash_fail.skel.h`. Runtime programs are executed with `bpf_prog_test_run_opts` against `pkt_v4`. Key programs include `stash_rb_nodes`, `stash_plain`, `stash_local_with_root`, `unstash_rb_node`, `refcount_acquire_without_unstash`, and `stash_refcounted_node`.

## Control flow
Each named subtest opens and loads a fresh skeleton, runs one or more programs, and validates return values. `local_kptr_stash_unstash` first stashes nodes then expects unstash to return `42`. `refcount_acquire_without_unstash` checks behavior before and after stashing a refcounted node. Failure coverage is delegated to `RUN_TESTS(local_kptr_stash_fail)`.

## Dependencies
Requires BPF kptr/refcount support, packet fixtures from `network_helpers.h`, generated skeletons, and verifier expectations encoded in the fail object.

## Integration points
The test exercises BPF kfunc lifetime rules through the selftest runner and BPF program test-run API. It feeds the BPF programs synthetic packet context rather than live networking.

## Risks
Return values encode BPF-side state machine behavior. The failure suite is sensitive to verifier policy changes. Each subtest uses a fresh skeleton, so cross-test state is intentionally absent.

## Test/build signals
Passing signals are successful skeleton loads, zero program return values for stash operations, `42` for successful unstash/acquire-after-stash paths, and expected verifier failures in the fail skeleton.
