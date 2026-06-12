# Research: sources/linux/mm/debug_page_alloc.c

## Purpose
This file implements early boot controls and helper functions for debug page allocation and guard-page behavior.

## Important APIs/Data Structures
- `_debug_pagealloc_enabled_early` records early boot selection for debug page allocation and is exported.
- `_debug_pagealloc_enabled` and `_debug_guardpage_enabled` are static keys used by fast paths.
- `_debug_guardpage_minorder` configures the maximum order that can become a guard page.
- `__set_page_guard()` marks a page as a guard page and stores the order in page private data.
- `__clear_page_guard()` clears guard-page state.

## Control Flow
The `debug_pagealloc` early parameter parses a boolean into `_debug_pagealloc_enabled_early`. The `debug_guardpage_minorder` early parameter parses and bounds-checks a minimum order. During page allocator operation, callers use `__set_page_guard()` to convert eligible lower-order pages into guard pages and `__clear_page_guard()` to restore them.

## Dependencies
The file depends on core MM page APIs, page isolation definitions, static keys, early parameter parsing, `kstrtobool()`, `kstrtoul()`, and page flag/private-data helpers.

## Integration Points
The page allocator consults the exported/static-key state and calls the guard helpers when debug page allocation or guard pages are active. Boot parameters provide the userspace/operator configuration surface.

## Risks
Incorrect guard-page order bounds could disrupt allocator behavior, so the parser rejects values greater than `MAX_PAGE_ORDER / 2`. Guard pages repurpose `page->private` for order storage and initialize `buddy_list`, so callers must only use these helpers in allocator-controlled states.

## Test/Build Signals
Build signals include exported debug page allocation state and successful early-parameter registration. Runtime signals are boot log messages for `debug_guardpage_minorder` and allocator behavior changes when debug page allocation or guard pages are enabled. No listed KUnit tests directly cover this file.
