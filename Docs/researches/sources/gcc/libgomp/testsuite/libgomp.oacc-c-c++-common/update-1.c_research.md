# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/update-1.c

## Purpose
Exercises `#pragma acc update device` and `#pragma acc update host` on mapped host arrays, covering whole-array transfers, partial transfers, stale-host/stale-device divergence, and host pointers manually associated with device allocations.

## Important APIs/Data Structures
Uses `acc_malloc`, `acc_map_data`, and `acc_is_present` together with OpenACC `update` and `parallel present` directives. The main data are three `float *` arrays `a`, `b`, and `c`, plus manually allocated device buffers `d_a`, `d_b`, and `d_c`.

## Control Flow
`main` allocates host and device buffers, maps the host pointers to device memory, then runs a long sequence of scenarios: full updates followed by copies from `a` to `b`, repeated updates to ensure persistence, updates after host-side mutation, partial device updates over half arrays, host updates on only a trailing or leading slice, and a final partial-device update over `a[2:4]`. After each scenario it checks exact host values and often rechecks presence with `acc_is_present`.

## Dependencies
Depends on libgomp's OpenACC runtime and explicit mapped-data support. The `dg-skip-if` line excludes configurations without separate device memory because the test relies on host and device states diverging between updates.

## Integration Points
This test directly targets the runtime path that updates already-mapped data rather than creating new mappings. Because it uses `acc_map_data`, it also covers interoperability between runtime API association and directive-based `update`/`present` clauses.

## Risks
The test is long and highly stateful, so debugging a failure requires reconstructing which earlier transfer changed host/device divergence. It also leaks the device buffers at process exit, acceptable for a testsuite binary but not representative of production code.

## Test/Build Signals
Marked `dg-do run`; all pass/fail logic is via `abort()`. The strongest signals are the value checks after each update permutation and the repeated `acc_is_present` assertions showing the mappings survive updates.
