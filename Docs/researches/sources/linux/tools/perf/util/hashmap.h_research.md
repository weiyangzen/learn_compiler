# Research: sources/linux/tools/perf/util/hashmap.h

## Purpose
`hashmap.h` declares a small generic hashmap API and iteration macros for perf utility code. It supports long-sized integer or pointer keys and values through macro casts.

## Important APIs and Data Structures
- `hash_bits` mixes a raw hash and selects high bits for a power-of-two bucket table.
- `str_hash` is a simple C-string hash helper.
- `hashmap_hash_fn` and `hashmap_equal_fn` define user-supplied hashing/equality.
- `struct hashmap_entry` stores a key, value, and next pointer; unions expose both integer and pointer views.
- `struct hashmap` stores callbacks, context, bucket array, capacity bits, and size.
- Insert strategies are `HASHMAP_ADD`, `HASHMAP_SET`, `HASHMAP_UPDATE`, and `HASHMAP_APPEND`.
- Public macros include `hashmap__add`, `hashmap__set`, `hashmap__update`, `hashmap__append`, `hashmap__delete`, `hashmap__find`, and all-entry/key-entry iteration variants.

## Control Flow
Users initialize or allocate a map with callbacks, then operate through the macro layer so pointer arguments are cast to `long` consistently. Iteration macros walk buckets and linked lists directly; safe variants cache the next pointer to permit removal during traversal.

## Dependencies
The header depends on `stdbool.h`, `stddef.h`, and `limits.h`. It assumes GCC/Clang support for statement expressions and `_Static_assert` in `hashmap_cast_ptr`.

## Integration Points
This is shared infrastructure for expression parsing, filename caching, evsel per-package masks, and other utility maps. Callbacks allow string, pointer identity, or integer-keyed maps without separate implementations.

## Risks
All keys and values must fit in `long`; this is enforced only for pointer outputs, not for arbitrary integer truncation on unusual platforms. The iteration macros expose internals, so callers can accidentally depend on bucket order. The map is not synchronized and does not free payloads automatically.

## Test and Build Signals
Compile users on 32-bit and 64-bit targets to validate pointer/integer assumptions. Unit tests should exercise typed macro calls, key-specific iteration, safe deletion during iteration, and string-hash use.
