# Research: sources/linux/tools/testing/selftests/cgroup/test_cpu.c

## Purpose
This test binary validates cgroup v2 CPU controller behavior, including subtree controller visibility, `cpu.stat` accounting, nice accounting, proportional `cpu.weight`, nested weight distribution, and `cpu.max` throttling.

## Important APIs/Data Structures
It defines `enum hog_clock_type`, `struct cpu_hogger`, and `struct cpu_hog_func_param`. Important helpers are `hog_cpus_timed()`, `run_cpucg_weight_test()`, `run_cpucg_nested_weight_test()`, and validation callbacks for overprovisioned and underprovisioned CPU loads.

## Control Flow
`main()` locates cgroup v2, enables `+cpu`, and runs a table of nine tests. Workload tests create temporary cgroups, write `cpu.weight` or `cpu.max`, spawn CPU-burning children with `cg_run()` or `cg_run_nowait()`, wait for completion, then compare `cpu.stat` counters against expected CPU time or proportional relationships.

## Dependencies
The file depends on pthreads for CPU hog threads, `get_nprocs()` for topology decisions, `clock_gettime()` and `nanosleep()` for workload duration, and cgroup v2 CPU controller files. It includes `kselftest.h` and `cgroup_util.h`.

## Integration Points
This test exercises the CPU controller through the shared cgroup utility layer. It integrates with the selftests build as a generated cgroup test program and uses `values_close_report()` for diagnostic tolerance checks.

## Risks
CPU scheduling tests can be noisy on busy or undersized systems. Underprovisioned tests skip if fewer than four processors are present. Wall-clock and process CPU-time accounting assumptions can be affected by throttling, host load, virtualization, or CPU hotplug.

## Test/Build Signals
The kselftest plan has nine cases: subtree control, stats, nice, two flat weight tests, two nested weight tests, and two quota tests. Skips usually mean insufficient CPUs or absent v2 CPU controller; failures point to accounting, distribution, or throttling regressions.
