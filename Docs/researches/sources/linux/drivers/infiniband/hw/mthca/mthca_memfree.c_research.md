# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_memfree.c

## Purpose
This file implements memory-free-mode backing memory for MTHCA firmware objects. It allocates ICM pages, maps and unmaps object-table chunks into HCA virtual space, pins user doorbell pages, and manages kernel doorbell records for Arbel-style devices.

## Important APIs and Data Structures
`struct mthca_icm` is a list of `struct mthca_icm_chunk` scatterlists. `struct mthca_icm_table` is a chunked object table with per-chunk refcounts. `struct mthca_user_db_table` tracks pinned userspace doorbell pages. `struct mthca_db_table` and `struct mthca_db_page` allocate coherent kernel doorbell records. Main APIs include `mthca_alloc_icm()`, `mthca_free_icm()`, `mthca_table_get()`, `mthca_table_put()`, `mthca_table_find()`, user DB map/unmap helpers, and kernel DB allocation/free helpers.

## Control Flow
ICM allocation tries large orders first, fills chunks, maps scatterlists for DMA, and falls back to smaller orders on failure. `mthca_table_get()` converts an object number into a table chunk, allocates and maps a 256 KB ICM chunk when the refcount is zero, then increments the refcount. `mthca_table_put()` decrements the refcount and unmaps/frees the chunk at zero. User doorbell mapping validates index/address alignment, pins one page with long-term write access, DMA maps it, and maps it into UARC space. Kernel DB allocation searches type-specific page groups, allocates coherent pages as needed, maps them to driver UAR context, and writes the encoded QPN/type record.

## Dependencies
The code relies on Linux page allocation, scatter-gather DMA APIs, `pin_user_pages_fast()`, mutexes/bitmaps, and firmware commands `MAP_ICM`, `UNMAP_ICM`, and `MAP_ICM_page`.

## Integration Points
QP, CQ, SRQ, MR, and EQ table code call `mthca_table_get()`/`put()` before using mem-free firmware contexts. Provider ucontext/QP/CQ/SRQ creation maps user doorbell pages through this file. `mthca_uar.c` initializes and tears down kernel doorbell tables.

## Risks
Refcount imbalance leaks ICM or unmaps live firmware contexts. `mthca_table_find()` only works for lowmem tables, so callers must not use it for highmem-backed tables. User DB cleanup intentionally defers unmapping until ucontext teardown, increasing the importance of correct refcounts and pinned-page lifetime handling.

## Test and Build Signals
Compile coverage should include `CONFIG_INFINIBAND_MTHCA` on mem-free hardware paths. Runtime validation should exercise QP/CQ/SRQ/MR create-destroy loops, userspace doorbell mapping, and error injection around DMA/map failures while watching for UARC leak warnings.
