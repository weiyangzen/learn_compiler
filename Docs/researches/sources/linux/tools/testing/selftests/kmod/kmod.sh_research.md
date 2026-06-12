# Research: sources/linux/tools/testing/selftests/kmod/kmod.sh

## Purpose

`kmod.sh` stress-tests the kernel module loader paths exposed by the `test_kmod` kernel module, covering `request_module()`, filesystem `get_fs_type()`, concurrency limits, invalid module/filesystem names, disabled/nonexistent modprobe paths, and address-visibility restrictions.

## Important APIs and Data Structures

- `ALL_TESTS` lists test IDs, recommended iteration counts, and enable flags for tests `0001` through `0013`.
- Environment defaults include `DEFAULT_KMOD_DRIVER`, `DEFAULT_KMOD_FS`, `PROC_DIR`, `MODPROBE_LIMIT`, `DIR`, and `DEFAULT_NUM_TESTS`.
- Sysfs control helpers write files under `/sys/devices/virtual/misc/test_kmod0/`, such as `config_test_case`, `config_num_threads`, `config_test_driver`, `config_test_fs`, `trigger_config`, and `reset`.
- Test functions `kmod_test_0001()` through `kmod_test_0013()` implement invalid-name, missing-module, normal, multithreaded, modprobe path, and CAP_SYSLOG visibility scenarios.

## Control Flow

The script checks for `modprobe`, `kmod`, minimum kmod version, and root. It sets defaults, loads `test_kmod` if needed, saves `/proc/sys/kernel/modprobe`, installs an exit trap to restore it, then parses arguments to run all tests, one test once, one test a recommended number of times, a custom count, or a watch loop. Each test configures the kernel module through sysfs, triggers the operation, and validates `test_result`.

## Dependencies

It depends on bash, root privileges, `modprobe`, `kmod` version greater than 19, the `test_kmod` kernel module and its sysfs ABI, `/proc/sys/kernel/modprobe`, optional `capsh` for visibility tests, and suitable modules/filesystems to load/unload.

## Integration Points

The kmod selftest Makefile registers this script. The kernel module ABI is documented implicitly by the config file and sysfs paths this script writes. Kselftest interprets exit code 4 as skip when prerequisites are missing.

## Risks

The script changes global module-autoload configuration and must restore it on exit. Stress tests can create high concurrency and require substantial memory. Defaults assume `xfs` and `test_module` are initially unloadable; environments may need overrides. The test aborts on first error due to `set -e`, so partial state handling matters.

## Test and Build Signals

Runtime success is completion of the selected test set with expected return codes from the kernel module and restoration of `/proc/sys/kernel/modprobe`. Skip signals cover missing tools, old kmod, non-root execution, or absent `test_kmod` support.
