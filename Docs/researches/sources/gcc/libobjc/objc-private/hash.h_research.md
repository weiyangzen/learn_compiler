# Research: sources/gcc/libobjc/objc-private/hash.h

## Purpose
`objc-private/hash.h` declares the runtime's generic chained-hash container and provides inline helper hash and comparison functions. It is the interface used by internal subsystems that need small maps without depending on public APIs.

## Important APIs/Data Structures
The central structures are `struct cache_node` and `struct cache`, exposed through `node_ptr` and `cache_ptr`. Function-pointer types `hash_func_type` and `compare_func_type` parameterize key hashing and equality, while the API surface includes `objc_hash_new`, `objc_hash_delete`, `objc_hash_add`, `objc_hash_remove`, `objc_hash_next`, `objc_hash_value_for_key`, and `objc_hash_is_key_in_hash`. Inline helpers `objc_hash_ptr`, `objc_hash_string`, `objc_compare_ptrs`, and `objc_compare_strings` cover the common pointer- and string-keyed cases.

## Control Flow
The header itself has no runtime control flow except the inline helpers. Those helpers transform a pointer or string into a masked bucket index and provide equality tests suitable for `hash.c`'s bucket-walking logic.

## Dependencies
It depends on `<stddef.h>` and `<string.h>` plus the Objective-C `BOOL` type being available before inclusion. The comments explicitly state that users should include it only after the Objective-C base headers.

## Integration Points
`hash.c` implements the declared API, and `init.c` uses the pointer-key helpers for duplicate-class and `+load` caches. Any other runtime-private subsystem can reuse the same interface by choosing one of the inline hash/comparison pairs or supplying custom callbacks.

## Risks
Because the interface exposes mutable internal structures and assumes callers preserve invariants like power-of-two sizes and external synchronization, misuse is easy. The iterator contract also warns against modifying the hash during traversal, so callers that violate that rule risk corruption or missed entries.

## Test/Build Signals
The clearest build signal is that both the inline helpers and the out-of-line `hash.c` implementation compile with consistent type signatures. Runtime signals are correct bucket selection, stable resizing, and internal subsystems being able to share the API without needing ad hoc container code.
