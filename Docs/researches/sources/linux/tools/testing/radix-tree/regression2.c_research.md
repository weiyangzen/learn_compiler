# Research: sources/linux/tools/testing/radix-tree/regression2.c

## Purpose
Checks that tagging an empty range does not leave stale root tags that later make tagged gang lookup spin forever after tree extension and deletion.

## Important APIs/Data Structures
Defines page-cache style marks `PAGECACHE_TAG_DIRTY`, `PAGECACHE_TAG_WRITEBACK`, and `PAGECACHE_TAG_TOWRITE`, a minimal `struct page`, `page_alloc()`, and `regression2_test()`.

## Control Flow
The test fills one radix-tree chunk, tags the last slot dirty, calls `tag_tagged_items()` over a range that excludes that dirty item, extends the tree by inserting one more item, clears the original tag, deletes the original chunk, and finally performs a tagged slot lookup over the problematic range.

## Dependencies
Depends on radix-tree APIs, xarray marks, `tag_tagged_items()` from `test.c`, and the regression/test headers.

## Integration Points
Integrated as regression test 2 in the radix-tree suite. It models page writeback tag propagation behavior.

## Risks
The important failure mode is a hang in `radix_tree_gang_lookup_tag_slot()`. The local `page_count` monotonically increases and test state is static, so repeated invocation in one process would need cleanup discipline.

## Test/Build Signals
Expected to complete in milliseconds. It ends by deleting the remaining node and asserting `radix_tree_empty()`.
