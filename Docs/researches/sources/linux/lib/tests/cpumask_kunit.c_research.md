# Research: sources/linux/lib/tests/cpumask_kunit.c

## Purpose
This KUnit suite validates core `cpumask` query and iterator behavior for empty masks, full masks, possible CPUs, and built-in online/present/possible CPU masks.

## Important APIs/data structures
The file uses `cpumask_t` globals `mask_empty`, `mask_all`, and `mask_tmp`. Target APIs include `cpumask_empty()`, `cpumask_full()`, `cpumask_weight()`, `cpumask_first()`, `cpumask_first_zero()`, `cpumask_last()`, `cpumask_next()`, `cpumask_next_zero()`, `cpumask_and()`, `cpumask_andnot()`, `for_each_cpu()`, `for_each_cpu_wrap()`, `for_each_cpu_and()`, `for_each_cpu_andnot()`, and built-in masks like `cpu_possible_mask`.

## Control flow
The suite `.init` hook `test_cpumask_init()` clears `mask_empty` and sets all bits in `mask_all` before each case. Test cases validate weights, first/last/next positions, iterator counts against computed weights, and built-in iterator counts. The built-in online/present checks disable CPU hotplug while measuring dynamic masks.

## Dependencies
The file includes `<kunit/test.h>`, `<linux/cpu.h>`, and `<linux/cpumask.h>`. It depends on global CPU topology variables such as `nr_cpu_ids` and `nr_cpumask_bits`.

## Integration points
The suite name is `"cpumask"` and registration uses `kunit_test_suite(test_cpumask_suite)`. The Makefile builds it with `obj-$(CONFIG_CPUMASK_KUNIT_TEST) += cpumask_kunit.o`.

## Risks
Results depend on the boot CPU topology and configured mask size. Hotplug is disabled only around online/present built-in iterator checks; unexpected hotplug constraints could affect the test environment. The `MASK_MSG` macro is important for diagnosing topology-specific failures.

## Test/build signals
Passing means iterator counts match mask weights and first/last/next helpers return expected sentinel or CPU indices. Build success requires `CONFIG_CPUMASK_KUNIT_TEST`.
