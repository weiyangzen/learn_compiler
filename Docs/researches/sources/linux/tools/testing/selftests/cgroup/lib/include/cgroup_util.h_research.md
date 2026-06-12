# Research: sources/linux/tools/testing/selftests/cgroup/lib/include/cgroup_util.h

## Purpose
This header declares the shared cgroup selftest utility API and common constants used by the C cgroup tests. It provides a stable interface for reading and writing cgroupfs controls, spawning workloads in cgroups, testing values with tolerances, and handling v1 named hierarchy differences.

## Important APIs/Data Structures
The header defines `PAGE_SIZE`, `MB(x)`, `USEC_PER_SEC`, `NSEC_PER_SEC`, `TEST_UID`, `CG_THREADS_FILE`, `CG_NAMED_NAME`, `CG_PATH_FORMAT`, and `DEFAULT_WAIT_INTERVAL_US`. Inline helpers `values_close()` and `values_close_report()` compare measurements with percentage tolerance. The exported function declarations mirror `cgroup_util.c`, including cgroup path helpers, control-file I/O, process migration, cgroup destruction, clone3 helpers, proc readers, inotify wait preparation, and `cg_test_v1_named`.

## Control Flow
The header itself has no runtime flow beyond inline comparisons. The macros influence callers at compile time: `CG_THREADS_FILE` selects `cgroup.threads` or `tasks`, and `CG_PATH_FORMAT` selects v2 or named-v1 `/proc/*/cgroup` line matching based on `cg_test_v1_named`.

## Dependencies
It includes `stdbool.h` and `stdlib.h` and expects callers to include headers that provide declarations for types such as `ssize_t`, `useconds_t`, and `pid_t` where needed. `values_close_report()` writes diagnostic failures to `stderr`.

## Integration Points
All cgroup selftest C files include this header. `libcgroup.mk` adds the include directory to `CFLAGS`, and the library implementation provides the symbols.

## Risks
`MB(x)` is a shift macro and can overflow or surprise if used with narrow or side-effect expressions. `values_close()` uses `(a + b)` as the denominator basis, which is appropriate for these tests but not a general relative-error helper. The macros tied to `cg_test_v1_named` depend on that global being initialized before use.

## Test/Build Signals
Successful build requires this header to match `cgroup_util.c` exports. Runtime signal comes indirectly from every cgroup selftest that uses these helpers; declaration drift will show up as compile or link failures.
