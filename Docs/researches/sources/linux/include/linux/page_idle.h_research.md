# Research: sources/linux/include/linux/page_idle.h

## Purpose
Declares page-idle tracking helpers and bitmap operations used to monitor whether pages have been accessed.

## Important APIs/data structures
APIs include `page_idle_init`, `page_idle_get_page`, `page_idle_put_page`, `folio/page` idle and young test/set/clear helpers, bitmap read/write helpers, and arch/config-dependent stubs.

## Control flow
Idle tracking marks pages idle, later tests whether hardware/software young/accessed state has been observed, clears or propagates that state, and exposes bitmap operations for userspace or debug consumers.

## Dependencies
Depends on page flags, rmap/accessed-bit handling, page extension support in some configurations, and idle page tracking configuration.

## Integration points
Integrates MM aging/reclaim observability, `/sys/kernel/mm/page_idle`, and page access tracking diagnostics.

## Risks
Young/idle state is race-prone with concurrent faults and accesses. Callers must hold valid page references from `page_idle_get_page` before manipulating state.

## Test/build signals
Build signals include idle tracking compiling with enabled and stub configs. Runtime signals include bitmap reads/writes reflecting page access and no refcount leaks from get/put helpers.
