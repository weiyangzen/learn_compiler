# Research: sources/linux/tools/testing/selftests/mm/madv_populate.c

## Purpose
This file tests `MADV_POPULATE_READ` and `MADV_POPULATE_WRITE` behavior on private anonymous memory. It verifies support detection, protection compatibility, hole handling, actual pagemap population, and soft-dirty side effects.

## Important APIs/data structures
The test uses `mmap()`, `munmap()`, `madvise()`, `/proc/self/pagemap`, and helpers from `vm_util.h`: `pagemap_is_populated()`, `pagemap_is_softdirty()`, `clear_softdirty()`, and `softdirty_supported()`. The only global state is `pagesize`; `SIZE` fixes the main test range at 2 MiB.

## Control flow
`main()` determines page size, computes the test plan size, calls `sense_support()`, then runs protection, hole, population, and optional soft-dirty tests. `sense_support()` skips the whole test if either populate advice is unsupported. Each test allocates a range, performs a specific madvise operation, checks return values or pagemap bits, then unmaps the range.

## Dependencies
The file depends on Linux `MADV_POPULATE_READ` and `MADV_POPULATE_WRITE` definitions, procfs pagemap access, and kselftest reporting. Soft-dirty checks require kernel support and writable `/proc/self/clear_refs` behavior through `vm_util.h`.

## Integration points
It is a standalone mm selftest binary and reports individual kselftest results. It integrates with shared mm test utilities for pagemap and soft-dirty observation, which avoids local pagemap decoding.

## Risks
Pagemap access can be restricted by kernel policy. The hole tests intentionally create unmapped gaps and depend on `ENOMEM` semantics. Soft-dirty behavior is optional and skipped when unsupported, so coverage varies by kernel configuration.

## Test/build signals
Successful execution reports 16 baseline results plus 5 soft-dirty results when supported. Unsupported populate advice exits with skip. Failures are counted via `ksft_get_fail_cnt()` and produce an overall failure message.
