# Research: sources/linux/tools/testing/selftests/cgroup/Makefile

## Purpose
This Makefile builds and registers the cgroup selftest suite, including C test binaries, shell tests, helper files, and the shared libcgroup utility object.

## Important APIs/data structures
- Adds `-Wall -pthread` to `CFLAGS`.
- `TEST_FILES` includes `with_stress.sh`; `TEST_PROGS` includes cgroup shell tests.
- `TEST_GEN_FILES := wait_inotify` and `TEST_GEN_PROGS` lists C tests such as `test_core`, `test_cpu`, `test_cpuset`, `test_freezer`, `test_hugetlb_memcg`, `test_kill`, `test_kmem`, `test_memcontrol`, `test_pids`, and `test_zswap`.
- `LOCAL_HDRS` references clone3 and pidfd helper headers.
- Includes `../lib.mk` and `lib/libcgroup.mk`, then declares dependencies from each generated C test to `$(LIBCGROUP_O)`.

## Control flow
Make declares scripts, helper files, generated programs, local headers, and includes the common kselftest and libcgroup rules. The explicit target dependencies ensure cgroup tests link or rebuild after the shared utility object changes.

## Dependencies
The Makefile depends on the cgroup selftest support library, pthreads, common kselftest make rules, clone3/pidfd headers from sibling selftest directories, and all listed C/shell test sources.

## Integration points
It is the build entry point for `tools/testing/selftests/cgroup` and integrates many cgroup v1/v2 behavioral tests with the top-level kselftest system.

## Risks
- Shared utility changes affect many binaries, so dependency declarations must stay complete.
- Local header paths depend on sibling selftest directory layout.
- Shell and C tests often require root/cgroup namespace capabilities at runtime even when build succeeds.

## Test/build signals
Build signal is successful generation of all listed C test binaries and `wait_inotify`. Runtime signal is the kselftest harness executing both shell and C cgroup tests with pass/skip/fail results appropriate to host cgroup configuration.
