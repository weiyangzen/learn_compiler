# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/get_func_args_test.c

## Purpose
Validates `bpf_get_func_arg*` behavior for normal fentry/fexit/fmod_ret paths and fsession-specific function argument capture.

## Important APIs/Data Structures
Uses `get_func_args_test.skel.h`, `get_func_args_fsession_test.skel.h`, `bpf_prog_test_run_opts()`, BSS result flags, fmod-ret test program, and `trigger_module_test_read()`.

## Control Flow
The main test loads and attaches the skeleton, runs `test1` to trigger `bpf_fentry_test*`, runs `fmod_ret_test` to exercise modify-return and fexit paths, triggers the module read hook, then checks six result flags. The fsession variant attaches its skeleton, runs `test1`, and checks the session result flag.

## Dependencies
Requires generated skeletons, fentry/fexit/fmod_ret support, BPF test functions, and the BPF test module trigger path.

## Integration Points
Connects BPF trampoline argument inspection with libbpf skeleton attachment, test-run execution, and module-triggered probes.

## Risks
Expected fmod-ret retval combines a high-half marker and low-half return value; changes in test BPF programs or target functions require synchronized assertion updates.

## Test/Build Signals
Passing signals are successful load/attach, zero retval for `test1`, expected modified retval `1234 + 29` with marker bit, successful module trigger, and all result flags set.
