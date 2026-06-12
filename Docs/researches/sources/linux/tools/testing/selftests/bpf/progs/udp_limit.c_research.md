# Research: sources/linux/tools/testing/selftests/bpf/progs/udp_limit.c

## Purpose
This cgroup socket program implements a small UDP socket admission counter. It demonstrates socket-local storage tracking across socket create and release hooks.

## Important APIs and Data Structures
Globals `invocations` and `in_use` count hook calls and active tracked sockets. `sk_map` is socket storage. The helper `bpf_sk_storage_get` attaches per-socket state.

## Control Flow
The `cgroup/sock_create` hook increments invocation count, filters for UDP sockets, initializes socket storage, and increments active use. The `cgroup/sock_release` hook retrieves socket storage and decrements active use for tracked sockets.

## Dependencies
The file depends on socket family/type constants, cgroup socket hooks, and sk-storage map support.

## Integration Points
A userspace test attaches the hooks to a cgroup, opens and closes UDP sockets, and reads globals to verify accounting.

## Risks
Hook coverage differs by protocol and socket lifecycle. Missing storage on release must be handled without underflowing counters.

## Test/Build Signals
Successful load plus expected `invocations` and `in_use` changes around UDP socket creation/release are the primary signals.
