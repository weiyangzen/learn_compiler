# Research: sources/linux/tools/testing/radix-tree/regression1.c

## Purpose
Reproduces a historical radix-tree RCU retry deadlock where a reader could spin on an RCU-delayed indirect slot after root contraction and deletion.

## Important APIs/Data Structures
Defines a local `struct page` with mutex, RCU head, refcount, and index. Core routines are `page_alloc()`, `page_free()`, `find_get_pages()`, worker `regression1_fn()`, and `regression1_test()`.

## Control Flow
Two threads synchronize on a barrier. One repeatedly inserts two pages and deletes them under `xa_lock()`, queuing RCU frees. The other repeatedly scans with `xas_for_each()`, handles `xas_retry()`, checks page count under a mutex, verifies `xas_reload()`, and resets the xarray state on movement.

## Dependencies
Depends on pthread barriers, RCU registration, radix-tree/xarray APIs, `linux/gfp.h`, `linux/rcupdate.h`, and `printv()` from the test harness.

## Integration Points
Runs as part of the radix-tree regression suite through `regression1_test()`. It stresses lookup retry behavior shared with page-cache style readers.

## Risks
This test intentionally performs millions of iterations and can take noticeable time. A regression manifests as a hang rather than a clean failure. It relies on RCU shim behavior and pthread scheduling to expose the issue.

## Test/Build Signals
Expected to finish in under a minute. Build needs pthread and radix-tree user-space support. Assertion failures, pthread errors, or nontermination are failure signals.
