# Research: sources/linux/lib/test_kmod.c

## Purpose
- Provides a miscdevice/sysfs stress harness for the kernel module loader and filesystem-type loader paths. It can spawn many kthreads to call `request_module()` or `get_fs_type()` concurrently and reports aggregate results.

## Important APIs/Data Structures
- `enum kmod_test_case` selects `TEST_KMOD_DRIVER` or `TEST_KMOD_FS_TYPE`.
- `struct test_config` stores target module name, filesystem type, thread count, active test case, and result.
- `struct kmod_test_device_info` tracks per-thread return values, filesystem type pointers, kthread task, index, and module-put requirement.
- `struct kmod_test_device` owns the miscdevice, sysfs config, mutexes, completion, thread info array, and registered-device list node.
- Sysfs attributes include `trigger_config`, `config`, `reset`, `config_test_driver`, `config_test_fs`, `config_num_threads`, `config_test_case`, and `test_result`.

## Control Flow
- Late init registers the first `test_kmodN` miscdevice and optionally runs both tests when `force_init_test` is set.
- Userspace configures target names, thread count, and test case through sysfs, then writes `trigger_config`.
- The trigger validates config, starts one kthread per request, waits for all completions if setup succeeded, and tallies the first observed error into `test_result`.
- Filesystem tests call `get_fs_type()` and then drop module references through `module_put()` when required.
- Module exit stops still-running tests, deregisters miscdevices, and frees per-device configuration.

## Dependencies
- Depends on kmod, kthreads, miscdevice, sysfs attributes, vmalloc, and filesystem type APIs.
- Selftest comments point userspace to `tools/testing/selftests/kmod/kmod.sh`.

## Integration Points
- Integrates with `/sys/devices/virtual/misc/test_kmod*/` attributes and the module loader usermode-helper path.
- Exercises concurrency limits such as `get_kmod_umh_limit()` when available.

## Risks
- `test_kmod_put_module()` sets `need_mod_put` true after putting, which looks suspicious because completed threads may still appear to need a put in cleanup logic.
- Large thread counts can exhaust memory or usermode-helper capacity; the harness records OOM setup failures separately.
- Trigger return values indicate setup success, not necessarily test success; userspace must read `test_result`.

## Test/Build Signals
- Build signal is successful module compilation.
- Runtime signals include `Done: N threads have all run now`, per-thread result logs, and `test_result` showing 0 or the first failure.
- Setup failures return negative sysfs write status and may set `test_is_oom`.
