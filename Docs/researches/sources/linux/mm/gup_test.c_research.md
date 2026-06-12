# Research: sources/linux/mm/gup_test.c

## Purpose

`gup_test.c` provides a debugfs test driver for benchmarking and validating get-user-pages and pin-user-pages behavior. It exposes `/sys/kernel/debug/gup_test` with ioctl commands that exercise fast GUP, locked GUP, long-term pins, page dumping, and a persistent long-term pin/readback test.

## Important APIs/Data Structures

- Debugfs file setup: `gup_test_init()` creates `gup_test` with `debugfs_create_file_unsafe()` during `late_initcall()`.
- File operations: `gup_test_fops` uses `nonseekable_open`, `gup_test_ioctl()`, `compat_ptr_ioctl`, and `gup_test_release()`.
- Main ioctl worker: `__gup_test_ioctl()` consumes `struct gup_test` from `gup_test.h` and dispatches `GUP_FAST_BENCHMARK`, `GUP_BASIC_TEST`, `PIN_FAST_BENCHMARK`, `PIN_BASIC_TEST`, `PIN_LONGTERM_BENCHMARK`, and `DUMP_USER_PAGES_TEST`.
- Persistent long-term pin helpers: `pin_longterm_test_start()`, `pin_longterm_test_stop()`, `pin_longterm_test_read()`, and `pin_longterm_test_ioctl()`.
- Shared state: `pin_longterm_test_mutex`, `pin_longterm_test_pages`, and `pin_longterm_test_nr_pages`.

## Control Flow

`gup_test_ioctl()` first validates the ioctl number. Benchmark and basic-test commands copy a `struct gup_test` from userspace, call `__gup_test_ioctl()`, and copy the updated timing and size fields back. Persistent long-term commands are delegated to `pin_longterm_test_ioctl()` under `pin_longterm_test_mutex`.

`__gup_test_ioctl()` validates `size`, allocates a page-pointer array with `kvcalloc()`, takes `mmap_read_lock_killable()` for non-fast commands, and loops over the user-supplied virtual range in chunks of `nr_pages_per_call`. Each iteration calls the requested GUP/PUP API, accumulates successfully returned pages, and stops on short or failed progress. It records `get_delta_usec`, rewrites `size` to the processed byte count, verifies DMA pin state for pin commands, optionally dumps selected pages, times release, and frees temporary storage.

`put_back_pages()` releases pages according to the command: `put_page()` for ordinary GUP, `unpin_user_pages()` for pin commands, and either path for dump tests depending on `GUP_TEST_FLAG_DUMP_PAGES_USE_PIN`. `verify_dma_pinned()` checks `folio_maybe_dma_pinned()` and, for long-term benchmarks, `folio_is_longterm_pinnable()`.

`pin_longterm_test_start()` accepts `struct pin_longterm_test`, validates alignment, size, and flags, allocates persistent storage, and pins the whole range with either `pin_user_pages()` under `mmap_read_lock` or `pin_user_pages_fast()`. `pin_longterm_test_read()` maps each pinned page with `kmap_local_page()`, copies a page to the user-provided destination, and unmaps it with `kunmap_local()`. `gup_test_release()` stops any persistent test when the debugfs file is closed.

## Dependencies

The file depends on `gup_test.h` ioctl definitions, the exported APIs in `gup.c`, debugfs, userspace copy helpers, kernel time measurement, `kvcalloc()`/`kvfree()`, `mmap_read_lock_killable()`, folio pin inspection helpers, and highmem local mapping helpers.

## Integration Points

Userspace selftests or manual tools can open the debugfs file and issue the ioctls declared in `gup_test.h`. The driver is tightly coupled to the GUP/PUP exported API surface and is a direct runtime signal for page pin accounting, long-term pin filtering, and highmem-safe access to pinned pages.

## Risks

- `nr_pages_per_call` is not explicitly checked for zero; a zero value can make the benchmark loop fail to advance.
- The persistent long-term test uses global state, so only one active range is supported across all open file instances.
- `PIN_LONGTERM_TEST_READ` copies every pinned page into a user-supplied destination and relies on the caller to provide enough writable memory.
- Fast and non-fast start modes have different locking behavior; regressions in GUP fallback or long-term migration can show up as partial pins or loop termination.
- Page dump indices are 1-based in the ABI and are rewritten to zero when out of range, which is visible to the caller after copy-back.

## Test/Build Signals

Build with `CONFIG_DEBUG_FS` and the MM options that expose the GUP APIs used here. Runtime signals include creation of the `gup_test` debugfs file, successful fast and basic GUP/PUP benchmark ioctls, nonzero timing fields, correct release timing, warning-free DMA pin verification, expected page dumps for selected indices, successful start/read/stop of persistent long-term pins, and cleanup on file release.
