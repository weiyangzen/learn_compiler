# Research: sources/linux/tools/testing/selftests/locking/ww_mutex.sh

## Purpose
This script runs the in-kernel wait/wound mutex API test by loading and unloading the `test-ww_mutex` module. It exposes the module's result as a kselftest pass, fail, or skip.

## Important APIs/Data Structures
It uses `/sbin/modprobe -q -n test-ww_mutex` as a dry-run availability check, `/sbin/modprobe -q test-ww_mutex` to execute module init tests, `/sbin/modprobe -q -r test-ww_mutex` for cleanup, and kselftest skip code `4`.

## Control Flow
The script first checks whether the module can be found. If not, it prints a skip and exits 4. If the module loads successfully, it immediately unloads it and prints `locking/ww_mutex: ok`. If loading fails, it prints `[FAIL]` and exits 1.

## Dependencies
The script requires root/module-loading permissions, modprobe, and a kernel configured to build `test-ww_mutex` as an available module. The actual assertions are in the kernel module.

## Integration Points
It is registered by the locking Makefile as the sole test program in this directory. It bridges kselftest user-space execution with kernel module self-validation.

## Risks
Module load failures can reflect missing permissions, missing module files, or real ww_mutex test failures; the script only distinguishes dry-run absence from load failure. It assumes unloading after a successful load is safe and sufficient cleanup.

## Test/Build Signals
Skip means the module is unavailable. Pass means module init succeeded and unload completed. Fail means `modprobe test-ww_mutex` returned nonzero.
