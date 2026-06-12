# Research: sources/linux/lib/test_ubsan.c

## Purpose

`test_ubsan.c` intentionally executes undefined-behavior patterns to verify that the kernel UBSAN instrumentation reports them when the corresponding configuration options are enabled.

## Important APIs and Data Structures

- `typedef void (*test_ubsan_fp)(void)` defines test function entries.
- `UBSAN_TEST(config, ...)` logs the expected configuration gate for each case.
- `test_ubsan_array[]` lists enabled runtime cases: signed arithmetic overflow, truncation, shift errors, bounds errors, invalid bool/enum loads, and misaligned access.
- `skip_ubsan_array[]` documents skipped cases, currently division by zero, because they can oops the module.

## Control Flow

`test_ubsan_init()` iterates over `test_ubsan_array` and calls each test function. Each function uses volatile variables and optimizer barriers where needed so the compiler preserves the undefined operation long enough for UBSAN instrumentation to fire. Exit does nothing.

## Dependencies

The file depends on generic kernel, init, and module headers. Meaningful runtime behavior depends on UBSAN-related kernel configuration such as `CONFIG_UBSAN_INTEGER_WRAP`, `CONFIG_UBSAN_SHIFT`, `CONFIG_UBSAN_BOUNDS`, `CONFIG_UBSAN_BOOL`, `CONFIG_UBSAN_ENUM`, and `CONFIG_UBSAN_ALIGNMENT`.

## Integration Points

The module integrates with compiler-inserted UBSAN checks and kernel UBSAN reporting. It is a runtime probe of instrumentation coverage rather than a normal assertion-based test.

## Risks

The test deliberately performs undefined behavior, so it can produce noisy logs and may be sensitive to compiler optimization or architecture behavior. The division-by-zero case is excluded from execution because it can crash the module. Environments with UBSAN disabled will still load the module but will not emit the expected sanitizer diagnostics.

## Test and Build Signals

Successful load returns `0` after invoking all non-skipped cases. The primary test signal is the kernel log: each case logs the relevant config state and, when enabled, should trigger UBSAN reports. Absence of reports may be expected if the matching config is disabled.
