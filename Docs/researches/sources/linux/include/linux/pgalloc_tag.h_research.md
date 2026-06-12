# Research: sources/linux/include/linux/pgalloc_tag.h

## Purpose
Defines page-allocation tagging helpers used by memory allocation profiling to associate allocated pages with allocation code tags.

## Important APIs/Data Structures
When `CONFIG_MEM_ALLOC_PROFILING` is enabled, the header declares page-extension operations, compressed-reference state, kernel/module tag sections, and `pgalloc_tag_idx`. `union pgtag_ref_handle` tracks whether a tag reference came from page extension storage or compressed page flags. Helpers convert between indexes and `codetag_ref`, read/update/clear page tag references, return an `alloc_tag` for a page, and handle folio split/swap events. Disabled builds provide no-op or NULL stubs.

## Control Flow
If allocation profiling is enabled, `pgalloc_tag_get()` checks `mem_alloc_profiling_enabled()`, reads a page's tag reference from compressed flags or page extension storage, validates/subtract-checks the tag, converts it to `struct alloc_tag`, and releases page-extension state if needed. Updates use `try_cmpxchg()` when compressed into page flags.

## Dependencies
Depends on `linux/alloc_tag.h`, and under profiling on `linux/page_ext.h`, static keys, codetag helpers, page flags, folios, and optional module tag sections.

## Integration Points
Memory allocators and folio management call these helpers to maintain profiling attribution across allocation, clear, split, and swap operations.

## Risks
Compressed tag references must fit `alloc_tag_ref_mask` and offset fields. Module tag index conversion is invalid when modules are disabled. Page-extension lifetimes require matching get/put. Atomic flag updates must preserve unrelated page flags.

## Test/Build Signals
Build with profiling enabled/disabled and with modules enabled/disabled. Runtime tests should allocate tagged pages, fetch tags, clear tags, split/swap folios, and exercise compressed and page-extension storage modes.
