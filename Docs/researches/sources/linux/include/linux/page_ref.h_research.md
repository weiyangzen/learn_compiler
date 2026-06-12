# Research: sources/linux/include/linux/page_ref.h

## Purpose
Defines inline page and folio reference-count operations with optional tracepoint instrumentation.

## Important APIs/data structures
APIs include `page_ref_count`, `folio_ref_count`, `set_page_count`, `init_page_count`, add/sub/inc/dec operations, return/test variants, add-unless-zero/try-get helpers, and freeze/unfreeze operations for pages and folios.

## Control flow
Callers manipulate `_refcount` atomically, with trace hooks invoked when enabled. Freeze operations compare-and-exchange an expected count to zero for exclusive transitions, and unfreeze restores a count after the protected operation.

## Dependencies
Depends on atomic operations, page/folio structures, tracepoint configuration, VM debug checks, and MM reference-counting rules.

## Integration points
Integrates every page lifetime transition across the allocator, page cache, GUP, migration, reclaim, and filesystem code.

## Risks
Reference-count bugs become leaks, use-after-free, or premature freeing. Try-get helpers must be used when zero is possible, and freeze/unfreeze requires exact expected counts.

## Test/build signals
Build signals are inline compile coverage and optional tracepoint prototypes. Runtime signals include sane page counts, tracepoint events when enabled, and no VM_BUG_ON refcount assertions.
