# Research: sources/linux/include/linux/page-flags.h

## Purpose
Defines the main page and folio flag API for testing, setting, clearing, and deriving state such as locked, referenced, dirty, writeback, slab, compound, idle, hwpoison, movable, and typed page states.

## Important APIs/data structures
Important machinery includes `enum pageflags`, `PAGEFLAG`/`FOLIO_FLAG` generator macros, policy macros for head/tail/compound checks, mapping flag constants, `stable_page_flags`, writeback helpers, compound/huge page helpers, page type operations, and free/prep flag check masks.

## Control flow
MM code manipulates atomic bits in `page->flags` through generated accessors. Folio wrappers enforce head-page expectations, compound helpers detect large folios, page type ops encode special allocator states in mapcount/page_type fields, and check masks validate flags during allocation/free transitions.

## Dependencies
Depends on bitops, mm_types, page-flags layout, memory model configuration, debug VM, hugetlb, memory failure, idle tracking, and folio/page abstractions.

## Integration points
This header is a core integration surface for the page allocator, reclaim, filesystem cache, writeback, compound pages, slab, migration, memory failure, and userspace page flag reporting.

## Risks
Using the wrong accessor on tail pages or special page types can corrupt flags or trip debug checks. Flag semantics are highly concurrent and often require matching locks, refcounts, or memory barriers outside the accessor itself.

## Test/build signals
Build signals include generated accessor compile coverage across config combinations. Runtime signals include clean page-free/prep checks, correct `/proc/kpageflags`, stable writeback/dirty transitions, and no debug VM flag assertions.
