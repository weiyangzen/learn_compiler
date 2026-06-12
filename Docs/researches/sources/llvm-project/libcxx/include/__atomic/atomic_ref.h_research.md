# Research: sources/llvm-project/libcxx/include/__atomic/atomic_ref.h

## Purpose
Implements C++20 `std::atomic_ref`, enabling atomic operations on an existing suitably aligned object without owning storage.

## Important APIs/Data Structures
Important APIs/data structures include `__alignment_checker_type`, `__get_aligner_instance`, `__atomic_ref_base`, specializations `atomic_ref<T>`, `atomic_ref<integral>`, `atomic_ref<floating_point>`, `atomic_ref<T*>`, waitable traits, `required_alignment`, `is_always_lock_free`, `address()` in C++26, and the stored aligned pointer `__ptr_`.

## Control Flow
Construction stores the referenced object's address and asserts required alignment. Base operations clear padding where supported, validate memory orders, and call GCC-style `__atomic_*` builtins for store/load/exchange/compare-exchange. Padding-aware compare-exchange loops until value representation differs or exchange succeeds. Integral/pointer specializations add fetch operations; floating point uses native RMW when available or compare-exchange loops.

## Dependencies
Depends on assertions, atomic sync/wait traits, memory-order checks, floating-point helpers, GCC order conversion, concepts, byte/ptrdiff, addressof, alignment checks, copy-cv traits, unique object representation traits, trivially-copyable traits, and `cstring`.

## Integration Points
Works with `<atomic>` C++20 APIs and `atomic_sync.h` through waitable traits. It shares memory-order validation policy with `atomic.h` but uses GCC `__atomic` builtins directly because it operates on external storage.

## Risks
Referenced object lifetime and alignment are caller preconditions, with runtime assertions only in enabled modes. Padding-bit handling is subtle for compare-exchange. Pointer arithmetic uses byte-scaled builtins, and floating-point fallback loops must avoid stale expected values.

## Test/Build Signals
Tests should cover alignment assertions, trivially-copyable mandates, padding-containing structs, compare-exchange expected updates, wait/notify, integral/floating/pointer fetch operations, lock-free constants, and C++26 `address()`.
