# Research: sources/libbpf/src/hashmap.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/hashmap.c`
Purpose: implements a generic, non-thread-safe chained hash map for long-sized keys/values or pointer-sized payloads.

Important symbols/configuration:
- `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, `hashmap__free()` manage lifecycle.
- `hashmap_insert()` supports multiple insertion strategies: add, set, update, append.
- `hashmap_find()` and `hashmap_delete()` provide lookup/removal.
- Internal helpers `hashmap_grow()`, `hashmap_find_entry()`, `hashmap_add_entry()`, `hashmap_del_entry()` manage bucket chains and resizing.
- Growth policy starts at 4 buckets and expands when load would exceed 75%.

Dependencies:
- Uses callback-supplied hash/equality functions and the public macros/types from `hashmap.h`.
- Used elsewhere in this subset by `btf_dump.c` for duplicate-name tracking.

Integration role:
- Small reusable container for libbpf internals where pointer-or-integer polymorphism is enough and thread safety is not required.

Risks:
- No thread safety, no shrink-on-delete, and append mode intentionally allows duplicate keys.
- `hashmap__clear()` frees only the entry nodes; ownership of pointed-to keys/values is caller-defined and must be handled externally.
- `hashmap_insert()` computes the initial bucket hash before possible growth, then recomputes after growth; that logic is correct but easy to break if modified.

Study notes:
- The implementation is intentionally minimal; most type safety lives in the header macros.
- `HASHMAP_APPEND` effectively turns the structure into a multimap by prepending duplicates in the same bucket chain.
