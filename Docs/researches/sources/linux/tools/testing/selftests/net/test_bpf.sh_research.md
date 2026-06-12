# Research: sources/linux/tools/testing/selftests/net/test_bpf.sh

## Purpose
This minimal shell selftest loads the `test_bpf` kernel module and treats successful load/unload as the test result.

## Important APIs/Data Structures
- `/sbin/modprobe -q test_bpf` loads the module quietly.
- `/sbin/modprobe -q -r test_bpf` removes it after a successful load.

## Control Flow
The script attempts to load `test_bpf`. On success it removes the module, prints `test_bpf: ok`, and exits zero. On failure it prints `test_bpf: [FAIL]` and exits one.

## Dependencies
The test depends on the `test_bpf` kernel module being built and available in module search paths, root or sufficient module-loading privileges, and `/sbin/modprobe`.

## Integration Points
It is a legacy net selftest wrapper around the kernel module's internal BPF tests. The detailed assertions live in the module; this script only reports module load success.

## Risks
Failure can mean the module is missing, module loading is disallowed, kernel config is wrong, or an internal module selftest failed. The script has no kselftest skip handling, so missing prerequisites report as failure.

## Test/Build Signals
Build signal is availability of `test_bpf.ko`. Runtime success is exactly the `test_bpf: ok` line and exit status zero.
