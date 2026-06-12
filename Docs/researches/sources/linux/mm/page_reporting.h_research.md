# Research: sources/linux/mm/page_reporting.h

## Purpose
`page_reporting.h` is the MM-internal fast-path interface for free page reporting. It hides the reporting feature behind static keys and provides no-op stubs when page reporting is disabled.

## Important APIs and Data Structures
- `DECLARE_STATIC_KEY_FALSE(page_reporting_enabled)` exposes the runtime gate for hot paths.
- `extern unsigned int page_reporting_order` shares the configured minimum reporting order.
- `__page_reporting_notify()` is the out-of-line slow path implemented in `page_reporting.c`.
- `page_reported(page)` tests whether a free page has already been reported.
- `page_reporting_notify_free(order)` screens free events before scheduling reporting work.

## Control Flow
When `CONFIG_PAGE_REPORTING` is enabled, `page_reporting_notify_free()` first checks the static key, then compares the freed order against `page_reporting_order`, and finally calls `__page_reporting_notify()`. When disabled, `page_reported()` is always false and notification compiles to an empty inline.

## Dependencies
The header depends on page flags (`PageReported`), pageblock and isolation definitions, jump labels/static keys, slab helpers, pgtable types, scatterlists, and the public page reporting device structures from `<linux/page_reporting.h>`.

## Integration Points
The buddy allocator includes this header to cheaply notify page reporting after freeing high-enough-order pages. `page_reporting.c` defines the static key and slow-path worker that this header references.

## Risks
This header is intended for allocator hot paths, so any extra logic here directly affects free-page latency. The order filter means lower-order frees never schedule reporting even if later coalescing produces reportable pages, so periodic or subsequent high-order events matter. Correct stubbing is required to avoid feature-disabled build overhead.

## Test/Build Signals
Build signals are clean compilation with and without `CONFIG_PAGE_REPORTING`. Runtime signals include static key disabled/enabled behavior and whether freeing pages of orders below or above `page_reporting_order` triggers reporting work.
