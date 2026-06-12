# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_iter_batch.c

## Purpose
This test validates batched BPF socket iterator behavior for TCP and UDP sockets, especially iterator resume behavior when sockets are removed, added, or force a batch reallocation while iteration is in progress. It targets correctness of socket bucket traversal without skipping or repeating sockets.

## Important APIs/data structures
`struct iter_out` is the packed BPF iterator output containing a bucket/index and socket cookie. `struct sock_count` tracks how many times a cookie was seen. `struct test_case` describes resume scenarios with family, socket type, initial socket count, max count, connection count, optional ehash bucket forcing, and scenario callback. The generated `sock_iter_batch` skeleton exposes iterator programs for TCP/UDP reuseport buckets and TCP destruction.

## Control flow
`test_sock_iter_batch()` creates a netns, runs basic TCP and UDP bucket tests with one-at-a-time and bulk reads, then runs `do_resume_tests()`. Basic `do_test()` creates two reuseport buckets, reads part of one bucket, closes it, and verifies the second bucket is read correctly. Resume scenarios create reuseport listeners and sometimes established connections, attach an iterator, partially read, mutate the socket set using callbacks such as `remove_seen`, `remove_unseen`, `remove_all`, `add_some`, or `force_realloc`, then drain the iterator and validate cookie counts.

## Dependencies
Dependencies include BPF iterator support, generated skeletons, `SO_COOKIE`, reuseport server helpers, polling/accept helpers, netns creation through `ip`, and optional `sysctl net.ipv4.tcp_child_ehash_entries` changes for established TCP bucket forcing.

## Integration points
The file integrates live socket creation/destruction, BPF iterator reads, and kernel socket hash table behavior. It also uses a BPF iterator destroy program to delete established sockets by cookie when normal close is not sufficient for the scenario.

## Risks
The test is highly stateful. Socket hash bucket collisions, ehash sizing, close timing, and established connection ownership can affect observed order. It deliberately mutates buckets mid-iteration, so cleanup must close all FDs and restore sysctl state. Some assertions depend on seeing each socket exactly once by cookie.

## Test/build signals
Passing requires successful iterator creation, expected byte counts from reads, no duplicate cookie observations, correct handling of skipped/removed sockets, zero output when all remaining sockets are removed, and successful basic TCP/UDP bucket reads. Build requires `sock_iter_batch.skel.h`.
