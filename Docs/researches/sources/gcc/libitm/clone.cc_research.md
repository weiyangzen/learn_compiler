# Research: sources/gcc/libitm/clone.cc

## Purpose
Maintains the registry of transactional clone mappings used to redirect ordinary function pointers to TM-safe clones. It also defines the ABI entry points that either return the clone or force irrevocable execution when no clone is available.

## Important APIs/Data Structures
Defines `clone_entry`, `clone_table`, `find_clone`, `_ITM_getTMCloneOrIrrevocable`, `_ITM_getTMCloneSafe`, `_ITM_registerTMCloneTable`, and `_ITM_deregisterTMCloneTable`. The global `all_tables` linked list holds sorted clone tables registered by other parts of the runtime or generated code.

## Control Flow
Lookup walks the linked list of registered tables, uses a quick range test against the first and last sorted entry, and then performs binary search inside the candidate table. Registration sorts the supplied table with `qsort` and links it under protection of `serial_lock`; deregistration unlinks the matching table while holding the same exclusion mechanism.

## Dependencies
Includes `libitm_i.h` and relies on `gtm_thr()`, `serialirr_mode()`, `xmalloc`, and `gtm_thread::serial_lock`. The exclusion helper class depends on the current thread’s serial state so it can avoid recursive write-locking when already in serial mode.

## Integration Points
The `_ITM_getTMClone*` symbols are compiler/runtime ABI hooks used when instrumented code needs a transactional clone for an indirect call. Clone-table updates synchronize with the broader transaction system through `serial_lock` rather than a separate registry lock.

## Risks
The code assumes clone tables are sorted after registration and that lookup range checks remain valid for all entries. `_ITM_getTMCloneOrIrrevocable` intentionally changes execution mode when no clone exists, so a registration bug can silently degrade concurrency instead of crashing immediately.

## Test/Build Signals
Tests should cover successful clone lookup, safe failure in `_ITM_getTMCloneSafe`, and irrevocable fallback in `_ITM_getTMCloneOrIrrevocable`. Build issues are unlikely here; the main signals are behavioral regressions in indirect transactional calls or clone-table registration order.
