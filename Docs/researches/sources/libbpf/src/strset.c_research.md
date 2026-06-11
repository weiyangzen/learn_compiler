# Research: sources/libbpf/src/strset.c

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/strset.c`
Purpose: implements a deduplicating string table backed by a contiguous byte buffer plus hashmap lookups keyed by offsets into that buffer.

- Important symbols: `struct strset`; `strset__new()`, `strset__free()`, `strset__find_str()`, `strset__add_str()`; internal `strset_hash_fn()`/`strset_equal_fn()` hash strings by dereferencing stored offsets.
- Key logic/configuration: strings live in `strs_data`; the hashmap key/value is the byte offset of each unique string; both lookup and insert append candidate bytes first so a transient offset can be hashed/compared before committing `strs_data_len`.
- Dependencies: `hashmap.h`, `libbpf_add_mem()`, `str_hash()`, standard string/memory routines.
- Integration role: likely supports compact string-section construction or deduplicated metadata assembly elsewhere in libbpf.
- Risks: correctness depends on the append-without-commit trick; malformed `init_data` lacking proper NUL termination boundaries would break the initialization walk; offsets are returned as signed `int`, so very large tables may be awkward despite `size_t` backing storage.
- Study notes: `strset__find_str()` intentionally mutates spare buffer capacity for probing but does not advance logical length, which is unusual but efficient.
