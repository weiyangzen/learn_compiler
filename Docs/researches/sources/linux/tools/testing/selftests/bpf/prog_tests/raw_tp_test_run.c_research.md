# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/raw_tp_test_run.c

## Purpose
This test validates `BPF_PROG_TEST_RUN` for raw tracepoint programs, including context-size validation and explicit CPU selection with `BPF_F_TEST_RUN_ON_CPU`.

## Important APIs/data structures
- `args[2]` provides raw tracepoint context values; expected retval is their sum.
- `opts.flags = BPF_F_TEST_RUN_ON_CPU` enables CPU-targeted runs.
- Uses `/proc/self/comm` write to trigger the attached raw tracepoint naturally.
- Reads `/sys/devices/system/cpu/online` via `parse_cpu_mask_file()`.

## Control flow
The test reads online CPU state, opens/loads/attaches `test_raw_tp_test_run`, renames the current task to trigger the BPF program, and checks that normal attachment ran with `on_cpu == 0xffffffff`. It then runs the raw tracepoint program with too-small context and expects failure. With full context, it expects the sum retval. It iterates all online CPUs, sets `opts.cpu`, and verifies the skeleton's `on_cpu` field matches. Finally it checks invalid CPU returns `ENXIO` and nonzero CPU without the CPU-selection flag returns `EINVAL`.

## Dependencies
Requires generated skeleton, raw tracepoint test-run support, writable `/proc/self/comm`, and online CPU mask access.

## Integration points
The BPF program named `rename` is both attached to a raw tracepoint and invoked via test-run. Data section `on_cpu` reports the execution CPU.

## Risks
CPU hotplug between mask parsing and test-run could cause failures. The task rename trigger is process-global and can affect diagnostics. Errno assertions depend on exact kernel API behavior.

## Test/build signals
Pass requires natural raw tracepoint invocation, failure for undersized context, correct retval for valid context, correct `on_cpu` for each online CPU, `ENXIO` for invalid CPU, and `EINVAL` for missing CPU flag.
