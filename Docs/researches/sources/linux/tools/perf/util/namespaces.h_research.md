# Research: sources/linux/tools/perf/util/namespaces.h

## Purpose
`namespaces.h` declares namespace tracking structures and APIs used by perf to record namespace events and resolve files relative to sampled tasks' namespaces.

## Important APIs/data structures
`struct namespaces` stores start/end times and an array of `perf_ns_link_info` entries. `struct nscookie` carries saved namespace fds and cwd while temporarily entering a mount namespace. The opaque `struct nsinfo` API covers allocation/copy/refcounting, pid/tgid/nstgid accessors, PID namespace flags, mount namespace enter/exit, namespace-aware `realpath` and `stat`, root namespace detection, and `perf_ns__name`. `nsinfo__zput` combines put with pointer nulling.

## Control flow
Callers obtain an `nsinfo` for a pid, retain it with `nsinfo__get` as needed, perform namespace-aware file operations through wrapper functions or explicit enter/exit, and release it with `nsinfo__put`.

## Dependencies
The header depends on sys types/stat, Linux perf event namespace definitions, Linux refcounting, and internal RC checking wrappers. It declares `setns` when libc headers do not expose it.

## Integration points
The API is used by map, DSO, and event-processing code that must associate sample data with target namespaces or perform lookups inside a target mount namespace.

## Risks
`nscookie` is a manual scope guard: failing to call `nsinfo__mountns_exit` after a successful enter can leave the process in the wrong mount namespace. `struct nsinfo` internals are hidden by RC macros, so misuse is mostly around lifetime and null handling.

## Test/build signals
Compile coverage must include systems where `setns` is or is not declared. Runtime tests should exercise namespace records, mount namespace path resolution, PID namespace tgid/nstgid mapping, and reference count balance warnings.
