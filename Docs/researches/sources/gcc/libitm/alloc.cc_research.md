# Research: sources/gcc/libitm/alloc.cc

## Purpose
Implements per-transaction bookkeeping for allocations and deallocations so libitm can defer frees and undo allocation effects at commit or abort boundaries. It is the core allocator action log used by the higher-level C and C++ wrapper entry points.

## Important APIs/Data Structures
The central APIs are `gtm_thread::record_allocation`, `gtm_thread::forget_allocation` with and without size, and `gtm_thread::commit_allocations`. The main data structure is `gtm_alloc_action`, stored in the thread’s `alloc_actions` container and keyed by the allocation address.

## Control Flow
`record_allocation` inserts an action marked `allocated=true`; the `forget_allocation` variants insert a complementary action marked `allocated=false` and optionally preserve a sized free callback. `commit_allocations` iterates the pending actions at commit or abort time and invokes the recorded free callback only for the side of the transaction outcome that needs to materialize.

## Dependencies
Includes `libitm_i.h` and relies on `gtm_thread`, `gtm_alloc_action`, and the action container implementation defined elsewhere in libitm. The wrappers in `alloc_c.cc` and `alloc_cpp.cc` call into these methods, and `beginend.cc` triggers finalization through `commit_allocations`.

## Integration Points
This file sits between user-visible allocation wrappers and transaction lifecycle code. Its behavior is observable from `_ITM_malloc`, `_ITM_free`, and the mangled C++ new/delete wrappers because those frontends only record intent here and defer actual release to transaction end.

## Risks
The logic assumes no early deallocation before outermost commit and assumes address-based action entries are coherent for complementary allocate/free pairs. If an allocation callback is recorded incorrectly, the bug will usually manifest much later at commit or abort, which makes failures hard to localize.

## Test/Build Signals
Good signals are transactional tests that allocate and free memory across commit, abort, and nested transactions. Build-time coupling is light; most regressions here show up as behavioral issues in allocation wrapper tests rather than compilation failures.
