# Research: sources/linux/tools/testing/selftests/mm/test_vmalloc.sh

## Purpose
This wrapper loads the `test_vmalloc` kernel module with preset or manual parameters to exercise vmalloc allocator correctness, performance, stability, and per-CPU object allocation behavior.

## Important APIs/data structures
Key variables are `TEST_NAME="vmalloc"`, `DRIVER="test_vmalloc"`, `NUM_CPUS`, `NR_PCPU_OBJECTS`, `PERF_PARAM`, `SMOKE_PARAM`, `STRESS_PARAM`, and `PCPU_OBJ_PARAM`. Functions include `check_test_requirements()`, `check_memory_requirement()`, `run_performance_check()`, `run_stability_check()`, `run_smoke_check()`, `validate_passed_args()`, `run_manual_check()`, and `run_test()`.

## Control flow
After checking root, `modprobe`, and `CONFIG_TEST_VMALLOC=m` availability through `modinfo`, the script dispatches to `performance`, `stress`, `smoke`, or manual module-parameter mode. Before loading the module, preset paths call `check_memory_requirement()` to cap `nr_pcpu_objects` at about 90 percent of available memory per CPU.

## Dependencies
It depends on bash, root access, `modprobe`, `modinfo`, `getconf`, `/proc/cpuinfo`, and the `test_vmalloc` kernel module. Manual parameter validation depends on `modinfo` exposing valid module parameters and numeric values.

## Integration points
`run_vmtests.sh` runs `bash ./test_vmalloc.sh smoke` under the `vmalloc` category. The wrapper connects mm selftests to the in-kernel `test_vmalloc` module and its parameterized test matrix.

## Risks
The script loads the module but does not explicitly unload it. It validates manual values as positive numeric shell comparisons, so non-integer input can trigger shell errors. The memory cap reduces OOM risk but cannot fully account for concurrent system pressure.

## Test/build signals
Skip code 4 indicates missing root, modprobe, or module support. Success means `modprobe test_vmalloc ...` returned zero and the script printed completion guidance. Module failures appear through nonzero exit status or kernel log diagnostics.
