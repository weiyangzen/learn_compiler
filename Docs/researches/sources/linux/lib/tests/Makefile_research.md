# Research: sources/linux/lib/tests/Makefile

## Purpose
This Makefile selects and builds kernel library test objects, mostly KUnit suites, according to their `CONFIG_*` symbols. For this work item it is the build integration source for the listed KUnit test files under `sources/linux/lib/tests/`.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_...) += ...` object selections and per-object `CFLAGS_*.o` overrides. Relevant entries include `base64_kunit.o`, `bitops_kunit.o`, `bitfield_kunit.o`, `blackhole_dev_kunit.o`, `checksum_kunit.o`, `cmdline_kunit.o`, `cpumask_kunit.o`, `ffs_kunit.o`, `fortify_kunit.o`, `glob_kunit.o`, `hashtable_test.o`, `kunit_iov_iter.o`, `is_signed_type_kunit.o`, `list-private-test.o`, and `kfifo_kunit.o`.

## Control flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment when entering the `lib/tests` directory. Enabled Kconfig symbols append the matching object to the build. Per-object flags are applied before compilation; for example `bitfield_kunit.o` disables the structleak plugin, and `fortify_kunit.o` disables selected warnings plus structleak.

## Dependencies
This file depends on Kbuild, Kconfig symbols, compiler flag helper macros such as `cc-disable-warning`, and common Kbuild variables like `DISABLE_STRUCTLEAK_PLUGIN` and `CC_FLAGS_FTRACE`. The Makefile assumes the corresponding `.c` files exist in the same directory or subdirectories.

## Integration points
Each listed test file becomes reachable through its Kconfig symbol. The Makefile is the bridge between suite registration in source files and actual compilation into the kernel, module, or KUnit test image. It also includes unrelated library tests in the same directory, so changes here can affect broader test coverage.

## Risks
Incorrect object names or mismatched Kconfig symbols silently prevent tests from building. Per-object warning suppressions can hide real diagnostics if broadened. Moving a test file without updating this Makefile breaks build integration even if the KUnit suite source remains valid.

## Test/build signals
Build signals are the presence of the relevant `obj-$(CONFIG_...)` mapping and successful compilation when that config is enabled. For this group, all listed `lib/tests/*.c` files have explicit Makefile entries except the separate `sources/linux/lib/test_xarray.c`, which is outside this `lib/tests` Makefile.
