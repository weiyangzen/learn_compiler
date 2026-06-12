# Research: sources/gcc/libstdc++-v3/src/c++11/debug.cc

## Purpose
This file contains the runtime support for libstdc++ debug mode, especially safe-iterator bookkeeping, container/iterator diagnostics, and thread-aware sequence locking. It is the operational core behind `_GLIBCXX_DEBUG` checks.

## Important APIs/Data Structures
Important helpers include `get_safe_base_mutex`, `swap_its`, `swap_seq_single`, `swap_ucont_single`, `lock_and_run`, `detach_all`, `acquire_sequence_ptr_for_lock`, and `reset_sequence_ptr`. The file also defines the large `_S_debug_messages` table used by debug-mode diagnostics, plus the logic that coordinates `_Safe_sequence_base`, `_Safe_iterator_base`, and `_Safe_unordered_container_base`.

## Control Flow
The common pattern is to identify the owning sequence, acquire one or two mutexes in address order to avoid deadlock, then mutate iterator linked lists or container version numbers. Swap and detach operations update iterator back-pointers so existing iterators still reference the correct sequence objects after structural changes.

## Dependencies
It depends on the debug headers under `<debug/...>`, atomicity helpers, `cxxabi.h` for demangling, and the mutex-pool interface from `mutex_pool.h`. Thread-aware paths consult `__is_single_threaded()` and use atomic loads/stores when sequences can race with other threads.

## Integration Points
Every debug container and safe iterator routes invariant maintenance through this file. It therefore sits between container operations, iterator state tracking, diagnostic formatting, and the shared mutex pool used elsewhere in libstdc++.

## Risks
The biggest risks are concurrency errors and stale iterator-sequence links, because the file manually rewires intrusive linked lists under mixed single-threaded and multithreaded assumptions. Diagnostic quality also depends on the message table remaining synchronized with formatter expectations.

## Test/Build Signals
Strong signals are debug-mode container tests that exercise iterator invalidation, container swaps, unordered local iterators, and concurrent access paths. Build success alone is weak here; behavior needs runtime validation with deliberate invariant violations.
