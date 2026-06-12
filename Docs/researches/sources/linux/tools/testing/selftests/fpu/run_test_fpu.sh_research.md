# Research: sources/linux/tools/testing/selftests/fpu/run_test_fpu.sh

## Purpose
Loads the `test_fpu` kernel module and stress-runs the user helper across all online CPUs.

## Important APIs/Data Structures
Uses root check, `modprobe`, `modinfo`, debugfs path `/sys/kernel/debug/selftest_helpers/test_fpu`, `getconf _NPROCESSORS_ONLN`, and `rmmod`.

## Control Flow
Checks prerequisites, loads module, mounts debugfs if needed, then runs 1000 waves of `./test_fpu` processes equal to online CPU count before unloading the module.

## Dependencies
Requires root, `CONFIG_TEST_FPU=m`, debugfs, and the compiled `test_fpu` binary in the working directory.

## Integration Points
Kselftest entry point for FPU tests, orchestrating kernel module setup around `test_fpu.c`.

## Risks
Large process fanout can be expensive on many-core systems. The script does not explicitly wait inside each loop, so process accumulation depends on runtime speed.

## Test/Build Signals
Skip exits use `4` for missing modprobe/module/debugfs; helper failures print `[FAIL]` from child processes.
