# Research: sources/libbpf/src/hashmap.h

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/hashmap.h`
Purpose: public/internal interface for the generic hashmap, including hashing helpers, polymorphic macros, entry/map structs, and iteration helpers.

Important symbols/configuration:
- `hash_bits()` applies multiplicative hashing and selects upper bits; architecture-dependent constants are chosen based on `size_t` width.
- `str_hash()` is the built-in C-string hash used by clients like `btf_dump.c`.
- `struct hashmap_entry` stores `key/value` as unions of `long` and pointer forms.
- `enum hashmap_insert_strategy` defines add/set/update/append semantics.
- Macro layer (`hashmap__insert`, `hashmap__find`, `hashmap__delete`, iterator macros) hides casting and enforces pointer-size compatibility through `hashmap_cast_ptr()`.

Dependencies:
- Pure header dependency for clients; implementation lives in `hashmap.c`.

Integration role:
- Gives libbpf call sites a low-overhead generic map API without templates or duplicated typed containers.

Risks:
- The API assumes keys/values fit into `long`; it is not suitable for arbitrary-width payloads.
- `hashmap_cast_ptr()` relies on compile-time size checks and macro casting; misuse can still be subtle at call sites.
- Iteration macros expose raw bucket chains, so deletion/update during iteration requires the `_safe` variants.

Study notes:
- The header explains the intended polymorphism model clearly; read the macro comments before reading call sites.
- `hashmap__for_each_key_entry()` is important for append/multimap use cases, where plain `find` only returns the most recently inserted matching entry.
