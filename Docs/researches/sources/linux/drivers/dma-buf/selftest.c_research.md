# Research: sources/linux/drivers/dma-buf/selftest.c

## Purpose
Implements the DMA-BUF selftest harness. It enumerates the registered test entry points, exposes module parameters to enable/disable them, supports subtest filtering, and runs the selected tests at module init.

## Important APIs/data structures
- `struct selftest { bool enabled; const char *name; int (*func)(void); }`
- Generated enum and test table from `selftests.h`.
- Core helpers:
  - `apply_subtest_filter()`
  - `__subtests()`
  - `set_default_test_all()`
  - `run_selftests()`
- Module lifecycle: `st_init()` / `st_exit()`

## Control flow
The file uses macro expansion over `selftests.h` to build the test index, test descriptor array, and one module parameter per test. If no individual test parameter is enabled, `set_default_test_all()` turns all top-level tests on. `run_selftests()` then executes enabled tests in declaration order and treats positive return values or `-ENOTTY` as misuse of the selftest ABI.

Nested subtests use `__subtests()`, which applies the optional `st_filter` string, yields periodically, aborts on pending signals, logs each subtest execution, and stops on the first hard failure.

## Dependencies
- `selftest.h` / `selftests.h`
- Kernel module parameter infrastructure, logging, task scheduling, and slab allocation.

## Integration points
- Top-level aggregator for `st-dma-fence.c`, `st-dma-fence-chain.c`, `st-dma-fence-unwrap.c`, and `st-dma-resv.c`.
- Uses the shared `subtests()` helper contract consumed by those files.

## Risks
- Filter parsing is permissive string processing; malformed filters silently alter which tests run.
- The harness stops on first top-level test failure, so later tests may not execute.

## Test/build signals
- Build signal: only present when `CONFIG_DMABUF_SELFTESTS` is enabled.
- Runtime signal: logs `dma-buf: Running <test>` for top-level tests and `dma-buf: Running <caller>/<subtest>` for nested subtests.
- Functional signal: `st_filter` and per-test module params control test selection.
