# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/unique_ptr.h

## Purpose
Implements `std::unique_ptr` for scalar and array ownership, default deleters, comparisons, swap, hashing, and stream output support.

## Important APIs/Data Structures
`default_delete<T>`, `default_delete<T[]>`, `unique_ptr<T, D>`, `unique_ptr<T[], D>`, constructors, move assignment, `release`, `reset`, `swap`, `get`, `get_deleter`, `operator bool`, dereference/indexing, comparison operators, `make_unique` helpers where enabled, and `hash<unique_ptr>` support are the main APIs.

## Control Flow
A `unique_ptr` stores pointer and deleter in a `__compressed_pair`. Destruction calls `reset()`, which invokes the deleter on the old pointer if non-null. Move construction/assignment transfers the pointer with `release()` and forwards or assigns the deleter according to SFINAE constraints. Array specialization adds pointer-conversion checks and `operator[]`.

## Dependencies
Depends on compressed pairs, pointer traits, type traits for deleter and pointer convertibility, move/forward/swap utilities, `nullptr`, functional hash support, ostream forward declarations, and `cstddef`.

## Integration Points
Used throughout libc++ as the primary single-owner RAII primitive and as an interop source for `shared_ptr` construction.

## Risks
Deleter reference and rvalue rules are subtle and guarded by SFINAE. Array conversion must reject unsafe derived-to-base array ownership. Empty-deleter compression affects ABI and object size.

## Test/Build Signals
Build signals are scalar/array instantiation with value, reference, pointer, and stateful deleters. Test signals include move-only behavior, release/reset deletion, custom pointer types, array indexing and deletion, unsafe conversion rejection, comparisons with null, swap/noexcept, hash, and stream output.
