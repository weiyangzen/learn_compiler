# Research: sources/linux/mm/balloon.c

## Purpose

`balloon.c` provides common helper code for memory balloon drivers. It manages balloon page allocation, enqueue/dequeue accounting, offline page marking, and optional migration support for balloon-inflated pages.

## Important APIs and Data Structures

- Exported APIs include `balloon_page_list_enqueue()`, `balloon_page_list_dequeue()`, `balloon_page_alloc()`, `balloon_page_enqueue()`, and `balloon_page_dequeue()`.
- `balloon_pages_lock` serializes all balloon page-list and isolated-page updates.
- `struct balloon_dev_info` supplies the page list, isolated-page count, optional managed-page accounting flag, and migration callback.
- Page state uses `PageOffline`, `PageMovableOps`, `page_private()`, and `page->lru`.
- Migration support registers `balloon_mops` with `set_movable_ops(..., PGTY_offline)`.

## Control Flow

Balloon drivers allocate candidate pages with `balloon_page_alloc()`, then enqueue them through a single-page or list API. Enqueue marks pages offline, records the balloon device in `page_private()` when migration is enabled, links them on the device list, updates managed-page counts if requested, and increments VM balloon counters.

Dequeue removes pages from the balloon list, restores managed-page accounting, clears balloon private data, updates VM counters, and returns pages to the caller for release. Optional migration isolates a balloon page from the list, delegates migration to the balloon driver callback, inserts the new page on success, fixes zone managed counts if needed, finalizes the old page, and releases it.

## Dependencies

The file depends on core MM page allocation and page flags, slab/export headers, balloon driver definitions, migration infrastructure, VM event accounting, node page-state accounting, and `CONFIG_BALLOON_MIGRATION` for movable-page hooks.

## Integration Points

Virtualization balloon drivers call these helpers to keep page state and accounting consistent while inflating or deflating guest memory. The compaction/migration subsystem interacts through the registered movable operations when balloon migration is enabled.

## Risks

Callers must not reuse `page->lru` while a page is enqueued. Dequeue may temporarily fail because pages are isolated for compaction, so drivers need accounting that tolerates `NULL` returns. A detected empty list with no isolated pages during expected dequeue triggers `BUG()`. Migration callbacks must preserve balloon semantics and reference counts; cross-zone migration requires managed-page-count fixup.

## Test and Build Signals

Build signals include successful `CONFIG_BALLOON` builds with and without `CONFIG_BALLOON_MIGRATION`. Runtime signals include correct `BALLOON_INFLATE`, `BALLOON_DEFLATE`, and `BALLOON_MIGRATE` VM events, `NR_BALLOON_PAGES` accounting, successful compaction interaction for movable balloon pages, and no leaked offline pages after inflate/deflate cycles.
