# Research: sources/gcc/libitm/containers.h

## Purpose
Provides a small internal vector container used throughout libitm for transaction-local logs and checkpoint arrays.

## Important APIs/Data Structures
Defines template `GTM::vector<T, alloc_separate_cl>`, storing `m_capacity`, `m_size`, and `entries`. Important methods are `push`, `pop`, `resize`, `clear`, `set_size`, `begin`, and `end`. Allocation routes through `xmalloc` and `xrealloc`.

## Control Flow
Construction allocates an initial backing store, `push` grows lazily via `resize_noinline`, and `pop` returns the last element if present. Growth doubles capacity up to thresholds, then rounds in larger chunks.

## Dependencies
Includes `common.h` for allocator helpers, cacheline-related constants, and branch prediction macros like `likely` and `unlikely`.

## Integration Points
`gtm_thread` uses this container for undo logs, read/write logs, user actions, and parent transaction checkpoints via `libitm_i.h`.

## Risks
`capacity()` returns `this->capacity`, which appears inconsistent with the member name `m_capacity`; that looks like a latent bug if instantiated. The container is intentionally non-copyable and does not manage element constructors/destructors like `std::vector`.

## Test/Build Signals
No direct tests here. Stability is indirectly signaled by runtime files that rely on push/pop correctness for rollback and commit bookkeeping.
