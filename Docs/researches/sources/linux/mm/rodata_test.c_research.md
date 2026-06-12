# Research: sources/linux/mm/rodata_test.c

## Purpose

`rodata_test.c` implements a small runtime functional test for read-only kernel data enforcement. It verifies that a constant placed in `.rodata` can be read, cannot be overwritten through a fault-tolerant kernel copy, remains unchanged, and that the `.rodata` section boundaries are page-aligned.

## Important APIs and Data Structures

- Public function: `rodata_test()`.
- Test object: `static const int rodata_test_data = TEST_VALUE`.
- Constants and symbols: `TEST_VALUE`, `__start_rodata`, and `__end_rodata`.
- Helpers: `READ_ONCE()`, `copy_to_kernel_nofault()`, `PAGE_ALIGNED()`, `pr_err()`, and `pr_info()`.

## Control Flow

`rodata_test()` first checks that `rodata_test_data` still equals `TEST_VALUE`. It then tries to copy zero over the constant using `copy_to_kernel_nofault()`. A successful copy means the data was writable and the test fails. If the write faults as expected, it checks that the value remains unchanged. Finally, it verifies both start and end rodata linker symbols are page-aligned and prints success only after all checks pass.

## Dependencies

The file depends on rodata test declarations, fault-tolerant kernel memory copying, MM page alignment helpers, and architecture section symbols from `asm/sections.h`.

## Integration Points

The integration point is the `rodata_test()` function, which is expected to be invoked by kernel initialization or architecture rodata test code when rodata protection should already be active. It reports only through kernel logs.

## Risks

The test is destructive only if rodata protection is broken; a successful write corrupts the static constant and causes immediate failure. If the test runs before rodata is marked read-only, it will report a false failure. Alignment failures point to linker script or section layout issues that can weaken page-level permission enforcement.

## Test and Build Signals

Expected success signal is `rodata_test: all tests were successful`. Failure signals identify the failed phase: initial data mismatch, writable test data, changed data, or unaligned `.rodata` boundaries. Build coverage depends on the configuration that calls `rodata_test()`.
