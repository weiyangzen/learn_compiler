# Research: sources/linux/drivers/gpu/drm/i915/selftests/scatterlist.c

## Purpose
This file contains mock selftests for scatter-gather table allocation, iteration, and trimming behavior used by i915. It verifies that coalesced scatterlist entries still expose pages in correct PFN order through multiple iterator APIs.

## Important APIs/data structures
`struct pfn_table` wraps an `sg_table` plus expected PFN range. `npages_fn_t` describes entry sizing strategies: `one`, `grow`, `shrink`, `random`, and `random_page_size_pages`. Validation helpers include `expect_pfn_sg()`, `expect_pfn_sg_page_iter()`, `expect_pfn_sgtiter()`, and `expect_pfn_sgtable()`. Test entry points are `igt_sg_alloc()`, `igt_sg_trim()`, and `scatterlist_mock_selftests()`.

## Control flow
`alloc_table()` allocates an sg table, populates entries with contiguous PFN ranges from a bias, and records the expected end PFN. `igt_sg_alloc()` tests prime-sized tables around powers of two and validates iteration. `igt_sg_trim()` allocates larger tables, calls `i915_sg_trim()`, and verifies entry counts and page ordering. Timeouts prevent long loops from hanging selftests.

## Dependencies
The file depends on Linux scatterlist APIs, prime number iteration, pseudo-random state, i915 selftest infrastructure, `i915_sg_trim()`, and i915 timeout helpers.

## Integration points
It protects assumptions made by GEM memory object code that walks sg tables by entry or page.

## Risks
The test assumes contiguous memmap PFNs for generated ranges and skips with `-ENOSPC` if sparse memmap breaks that assumption. It does not allocate real backing pages.

## Test/build signals
Success through `i915_subtests()` indicates sg allocation, trim, and iterator paths preserve expected ordering and lengths.
