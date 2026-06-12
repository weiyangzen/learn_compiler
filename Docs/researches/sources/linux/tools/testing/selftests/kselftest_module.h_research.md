# Research: sources/linux/tools/testing/selftests/kselftest_module.h

## Purpose
`kselftest_module.h` provides small helper macros for in-kernel selftest modules. It standardizes module-global test counters, zero/nonzero checks, and module init/exit boilerplate that reports kselftest-style totals through kernel logging.

## Important APIs/data structures
`KSTM_MODULE_GLOBALS()` declares `unsigned int total_tests` and `unsigned int failed_tests`. `KSTM_CHECK_ZERO(x)` increments the total, evaluates an expression, logs failure details with `pr_warn()` on nonzero results, and increments `failed_tests`. `KSTM_MODULE_LOADERS(__module)` emits `__module_init()` and `__module_exit()` functions and hooks them with `module_init()`/`module_exit()`.

## Control flow
A test module declares globals, runs checks with `KSTM_CHECK_ZERO()`, and uses `KSTM_MODULE_LOADERS()` to create the load/unload path. On module load the generated init function logs how many tests ran and failed, returning `-EINVAL` if any failed. On unload it logs module exit.

## Dependencies
The header depends on `<linux/module.h>` and `<linux/panic.h>`, and on module code providing `total_tests` and `failed_tests` via the globals macro. It uses kernel logging and standard module registration macros.

## Integration points
This header is for kernel modules under the selftests umbrella, not userspace harness tests. Generated loaders integrate with normal `insmod`/`rmmod` module lifecycle and encode test pass/fail status in module load success.

## Risks
The check macro evaluates `x` once but treats any nonzero value as failure, so it is best suited for functions returning zero on success. The generated init fails module loading on test failure, which can be desirable for automation but limits post-failure inspection from a loaded module. Counter names are fixed globals and can collide if a module defines incompatible symbols.

## Test/build signals
Build success requires kernel module compilation. Runtime pass is a successful module load with `failed_tests == 0`; failures are visible through `pr_warn()` and a negative init return.
