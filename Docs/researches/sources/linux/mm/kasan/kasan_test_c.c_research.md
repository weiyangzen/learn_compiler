# Research: sources/linux/mm/kasan/kasan_test_c.c

## Purpose
`kasan_test_c.c` is the C KUnit suite for validating KASAN bug detection across allocator, page, slab, mempool, stack, global, bitop, vmalloc, tag, Rust interop, and user-copy scenarios.

## Important APIs and Data Structures
The suite defines `kasan_kunit_test_cases[]` and registers `kasan_kunit_test_suite` with `kunit_test_suite()`. It uses `KUNIT_EXPECT_KASAN_RESULT()`, `KUNIT_EXPECT_KASAN_FAIL()`, `KUNIT_EXPECT_KASAN_FAIL_READ()`, and config-skip macros to express expected reports. `test_status` is updated by a console trace probe looking for `BUG: KASAN:` and asynchronous fault lines. The suite uses `kasan_kunit_test_suite_start()`, `kasan_kunit_test_suite_end()`, `kasan_save_enable_multi_shot()`, and `kasan_restore_multi_shot()`.

## Control Flow
Suite initialization requires KASAN to be enabled, enables KASAN multi-shot behavior, and registers a console trace probe. Each expectation macro clears report state, runs a deliberate invalid access, optionally forces an async hardware-tag fault, checks whether a report appeared, and re-enables hardware tag checks after synchronous faults. Individual cases allocate memory through kmalloc, page allocator, kmem_cache, mempool, vmalloc/vmap, user mapping helpers, or Rust glue, trigger a controlled out-of-bounds/use-after-free/double-free/invalid-free pattern, and clean up where possible.

## Dependencies
The file depends on KUnit, KASAN internals, trace console events, slab/page/vmalloc/mempool APIs, uaccess helpers, bitops, random, set_memory, module infrastructure, and optional Rust helper `kasan_test_rust_uaf()`. Many tests are gated by Kconfig checks for generic mode, tag modes, vmalloc KASAN, stack instrumentation, compiler behavior, Rust, and module/built-in status.

## Integration Points
The Makefile builds this into `kasan_test.o` under `CONFIG_KASAN_KUNIT_TEST`. It validates the behavior implemented by `common.c`, `generic.c`, `hw_tags.c`, `init.c`, `quarantine.c`, compiler instrumentation, and exported KUnit-only KASAN controls.

## Risks
The tests intentionally execute invalid memory operations, so expectation boundaries and cleanup are important to avoid corrupting unrelated kernel state. Hardware tag async/sync modes require special handling to force pending faults and re-enable checks. Some tests are skipped for known unsupported configurations to avoid false failures or crashes, such as generic page allocation redzones, HW tag memmove negative size, or module-only unavailable helpers.

## Test and Build Signals
The suite itself is the test signal, named `kasan`. It is built when `CONFIG_KASAN_KUNIT_TEST` is enabled, optionally with Rust when `CONFIG_RUST` is enabled. Passing tests indicate KASAN reports are produced and suppressed as expected across allocation classes, modes, and compiler instrumentation paths.
