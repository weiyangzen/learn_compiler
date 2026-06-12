# Research: sources/gcc/libstdc++-v3/include/bits/cow_string.h

## Purpose
This header provides the legacy libstdc++ copy-on-write `basic_string` implementation that is only enabled when `_GLIBCXX_USE_CXX11_ABI` is false. Its job is to supply the pre-C++11 ABI string layout, reference counting, mutation rules, and allocation strategy used by `<string>` in compatibility builds.

## Important APIs/Data Structures
- `basic_string<_CharT, _Traits, _Alloc>` is the main container type, with standard string typedefs plus legacy internal helpers.
- `_Rep_base` stores `_M_length`, `_M_capacity`, and atomic `_M_refcount`.
- `_Rep` extends `_Rep_base` and owns the allocation protocol via `_S_create`, `_M_dispose`, `_M_refcopy`, `_M_clone`, `_M_destroy`, `_S_empty_rep`, and `_M_refdata`.
- `_Alloc_hider` uses EBO to store the allocator alongside `_M_p`, the character-data pointer.
- Key mutation helpers are `_M_leak`, `_M_leak_hard`, `_M_mutate`, `reserve`, `resize`, `_M_copy`, `_M_move`, `_M_assign`, `_S_copy_chars`, and `_S_compare`.
- The shared empty string lives in `_Rep::_S_empty_rep_storage`, interpreted as a statically zero-initialized `_Rep`.

## Control Flow
1. Construction points `_M_data()` at the shared empty representation or at a freshly allocated `_Rep` created by `_Rep::_S_create`.
2. Read-only copies typically call `_Rep::_M_grab`, which increments the reference count with `_M_refcopy` when allocators match and the source is still sharable; otherwise it clones with `_M_clone`.
3. Any non-const access path that can expose writable storage goes through `_M_leak`; if the representation is shared, `_M_leak_hard` forces detachment by calling `_M_mutate(0, 0, 0)`, then marks the rep leaked to block future sharing.
4. Size-changing edits funnel through `_M_mutate`, which either reallocates and copies prefix/suffix segments into a new `_Rep` or performs in-place tail movement when capacity and exclusivity allow it.
5. Destruction and reassignment call `_M_dispose`, which decrements `_M_refcount` atomically and destroys storage only on the final release.
6. `reserve` clones to unshare or grow capacity, while `_Rep::_S_create` applies a growth heuristic that can double capacity and page-align larger allocations.

## Dependencies
- Includes `<ext/atomicity.h>` for `_Atomic_word`, `__atomic_add_dispatch`, `__exchange_and_add_dispatch`, and `__is_single_threaded`.
- Relies on libstdc++ internals such as `__gnu_cxx::__alloc_traits`, `__normal_iterator`, synchronization macros from `bits/c++config.h`, debug assertions, and exception helpers like `__throw_length_error` and `__throw_out_of_range_fmt`.
- Depends on `_Traits` for copying, moving, assigning, and terminator handling.

## Integration Points
- Included internally by `<string>` for the old libstdc++ ABI.
- Interacts with allocators through rebinding to both character and raw-byte allocation types.
- The implementation assumes debugger-facing layout where `_M_p` points directly at character storage and `_Rep` is found by stepping back one header.
- Compatibility notes in `_S_create` show it must preserve behavior expected by binaries compiled against older GCC/libstdc++ releases.

## Risks
- This is a legacy COW string; sharing, leaking, and mutation semantics are subtle and easy to break when touching iterator, reference, or allocator behavior.
- `_M_refcount` uses three semantic states (`-1`, `0`, `>0`), so incorrect transitions can create data races, double-frees, or accidental sharing of writable buffers.
- ABI constraints are strict: layout, empty-string representation, and `_S_create` semantics must remain compatible with old callers.
- Atomic reference management is optimized for multithreaded correctness but still relies on carefully chosen memory orders and invariants around `_M_is_shared`.

## Test/Build Signals
- The file is compiled only for configurations using the old string ABI, so build coverage depends on `_GLIBCXX_USE_CXX11_ABI == 0`.
- Inline comments reference libstdc++ defect resolutions and ABI compatibility obligations, indicating regression sensitivity around `reserve`, growth, and allocation.
- Any tests covering old-ABI `<string>` copy semantics, iterator invalidation, allocator propagation, and multithreaded destruction paths would exercise this header heavily.
