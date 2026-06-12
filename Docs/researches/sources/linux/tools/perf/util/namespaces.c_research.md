# Research: sources/linux/tools/perf/util/namespaces.c

## Purpose
`namespaces.c` tracks Linux namespace metadata for perf samples and provides helpers for resolving paths/stat calls inside another process's mount namespace. It also maps namespace IDs to names and tracks PID namespace translations.

## Important APIs/data structures
Public APIs include `perf_ns__name`, `namespaces__new`, `namespaces__free`, `nsinfo__new`, `nsinfo__copy`, `nsinfo__get`, `nsinfo__put`, namespace field accessors, `nsinfo__mountns_enter`, `nsinfo__mountns_exit`, `nsinfo__realpath`, `nsinfo__stat`, and `nsinfo__is_in_root_namespace`. `struct namespaces` stores namespace link info from `PERF_RECORD_NAMESPACES`. `struct nsinfo` is reference-counted via `RC_STRUCT` helpers and stores pid/tgid/nstgid, mount namespace path, PID namespace flag, and need-setns state.

## Control flow
`nsinfo__new` allocates a refcounted object, initializes pid fields, compares `/proc/self/ns/mnt` to the target pid's mount namespace, and reads `/proc/<pid>/status` for `Tgid`/`NStgid`. If mount namespaces differ, later `nsinfo__mountns_enter` opens current and target namespaces, calls `setns`, and saves cwd for restoration by `nsinfo__mountns_exit`. `nsinfo__realpath` and `nsinfo__stat` wrap that enter/exit pair.

## Dependencies
This file depends on procfs, `setns`, mount namespace constants, Linux refcount/RC checking helpers, perf event namespace records, and standard stat/open/chdir/realpath APIs.

## Integration points
DSO/map resolution code can use `nsinfo__realpath` or `nsinfo__stat` so file lookups reflect the sampled process's mount namespace. Namespace record handling uses `namespaces__new` to retain kernel-provided namespace link data.

## Risks
Target processes can exit while procfs is being read; the code intentionally clears setns state on init failure. Enter/exit must restore both namespace and cwd, and failures can leave lookups in the original namespace. `setns` requires permissions, so behavior may vary under containers and restricted users.

## Test/build signals
Useful tests include perf runs against processes in separate mount/PID namespaces, namespace record decoding, root namespace detection, and failure cases where the target process exits during initialization.
