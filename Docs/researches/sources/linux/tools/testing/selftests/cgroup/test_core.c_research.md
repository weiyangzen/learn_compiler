# Research: sources/linux/tools/testing/selftests/cgroup/test_core.c

## Purpose
This test binary validates core cgroup hierarchy semantics: domain/threaded cgroup rules, top-down controller constraints, populated events, process and thread migration, cgroup destruction races, and permission checks for migration through file descriptors and cgroup namespaces.

## Important APIs/Data Structures
The file uses `struct corecg_test { int (*fn)(const char *root); const char *name; }` and a `tests[]` table. Helper routines allocate anonymous memory, create a v1 named hierarchy fallback, migrate threads, open `cgroup.procs` under changed credentials, and clone into cgroups. Global `nsdelegate` records v2 mount delegation support.

## Control Flow
`main()` discovers a cgroup v2 root with `cg_find_unified_root()`, or mounts a named v1 hierarchy if v2 is unavailable. It enables memory on the root when available, then iterates the test table and reports kselftest pass/skip/fail. Individual tests create temporary cgroup trees, perform control-file writes such as `cgroup.type` or `cgroup.subtree_control`, validate kernel responses, and unwind by moving the current task back to root and destroying cgroups.

## Dependencies
The test depends on `kselftest.h`, `cgroup_util.h`, pthreads, clone3 support for some paths, root privileges for mount/chown/namespace operations, and cgroup v2 controller files. Some cases skip for named v1 mode or lack of `nsdelegate`.

## Integration Points
It is a central consumer of `cgroup_util.c` and is also invoked by `test_stress.sh` through `with_stress.sh`. It exercises the same kernel files that controller-specific tests rely on.

## Risks
The test mutates root `cgroup.subtree_control`, creates `/mnt/cg_selftest` for v1 fallback, and changes ownership of control files. Thread migration tests depend on `/proc/thread-self/cgroup` text formatting. Destruction tests intentionally kill tasks in temporary cgroups.

## Test/Build Signals
The kselftest plan contains 12 tests. Skips indicate absent v2, v1 fallback constraints, missing `nsdelegate`, or unsupported clone3-in-cgroup paths. Failures usually identify regressions in core cgroup topology, migration, or event behavior.
