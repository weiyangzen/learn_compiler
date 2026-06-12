# Research: sources/linux/lib/tests/fortify_kunit.c

## Purpose
This KUnit suite provides runtime coverage for `CONFIG_FORTIFY_SOURCE`. It verifies compile-time and dynamic object-size detection, allocation-size annotations, string API bounds behavior, memory API bounds behavior, and tracked read/write overflow reporting without panicking the kernel during tests.

## Important APIs/data structures
The file redefines `fortify_panic()` and `fortify_warn_once()` to call `fortify_add_kunit_error()`. It tracks `fortify_read_overflows` and `fortify_write_overflows` through named KUnit resources. Important fixtures include `struct fortify_padding` with guard words around a 32-byte buffer and `struct fortify_zero_sized` for zero-length array behavior.

Targeted APIs include `strlen()`, `strnlen()`, `strcpy()`, `strncpy()`, `strscpy()`, `strcat()`, `strncat()`, `strlcat()`, `memcpy()`, `memmove()`, `memscan()`, `memchr()`, `memchr_inv()`, `memcmp()`, and `kmemdup()`. Allocation-size tests cover `kmalloc`, `kzalloc`, `kcalloc`, `kmalloc_array`, `krealloc`, `kmemdup`, `vmalloc`, `vzalloc`, `__vmalloc`, `kvmalloc`, `kvcalloc`, `kvrealloc`, and devm allocation families.

## Control flow
`fortify_test_init()` skips the suite when `CONFIG_FORTIFY_SOURCE` is disabled, then registers named resources for overflow counters. Early tests validate known compile-time string lengths and control-flow-split unknown lengths. Macro-generated allocation tests compare `__builtin_object_size()` and `__builtin_dynamic_object_size()` for constant and dynamic sizes. Later string and memory tests intentionally perform in-bounds and out-of-bounds operations, checking counter increments and guard-word preservation.

## Dependencies
The suite includes KUnit device and test-bug headers, device, slab, string, and vmalloc APIs. It depends on compiler support for object-size builtins, with dynamic tests skipped when `__builtin_dynamic_object_size` is missing. The Makefile disables selected warnings and structleak for this object.

## Integration points
The suite name is `"fortify"` and registration uses `kunit_test_suite(fortify_test_suite)`. The Makefile builds it via `obj-$(CONFIG_FORTIFY_KUNIT_TEST) += fortify_kunit.o` and adds warning suppressions for expected edge-case code.

## Risks
This test intentionally invokes fortified overflow paths, so changes to fortify return-value conventions, warning behavior, or compiler builtins can affect expected counters. Optimizer assumptions are carefully managed with `volatile`, `OPTIMIZER_HIDE_VAR()`, and disabled warnings; small refactors can change object-size visibility. Some tests are skipped or behave differently depending on compiler support and `CONFIG_FORTIFY_SOURCE`.

## Test/build signals
Passing requires no guard-word corruption, expected read/write overflow counter increments, correct allocation object sizes, and expected return values for fortified string/memory helpers. Build success requires `CONFIG_FORTIFY_KUNIT_TEST`; runtime execution requires `CONFIG_FORTIFY_SOURCE=y` for meaningful coverage.
