# Research: sources/linux/net/rds/page.c

## Purpose
`page.c` provides an RDS page-fragment allocator that reduces memory waste for small payload fragments by caching unused page remainders per CPU.

## Important APIs/Data Structures
The file defines `struct rds_page_remainder`, per-CPU `rds_page_remainders`, `rds_page_remainder_alloc`, and `rds_page_exit`. Each remainder tracks a cached page, current offset, and local lock.

## Control Flow
Full-page-or-larger requests allocate a fresh highmem page and attach it to the scatterlist. Partial requests disable bottom halves, lock the current CPU remainder, discard too-small cached remnants, hand out an aligned fragment with an extra page reference when possible, or allocate and install a new page before retrying. Exit walks all possible CPUs and frees any cached remainder pages.

## Dependencies
This file includes `rds.h` and uses scatterlist, page allocation, highmem-capable GFP flags, local locks, and RDS stats counters.

## Integration Points
`message.c` uses `rds_page_remainder_alloc` while copying non-zerocopy message payloads from userspace. `ib_recv.c` uses it to allocate receive fragments. `rds_page_exit` is part of RDS module teardown.

## Risks
The allocator relies on page references held by SG users while the cached remainder's owner page can also be freed when exhausted. Offset alignment is fixed at 8 bytes, so callers needing stricter alignment must not assume more. The local lock/bottom-half discipline must be preserved because receive paths can run in softirq contexts.

## Test/Build Signals
Runtime signals include `s_page_remainder_hit` and `s_page_remainder_miss`, memory-leak checks at module exit, and copy/send tests with many sub-page messages. Build coverage needs local-lock APIs and scatterlist helpers.
