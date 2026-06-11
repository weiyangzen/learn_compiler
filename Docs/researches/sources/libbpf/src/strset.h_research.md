# Research: sources/libbpf/src/strset.h

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/strset.h`
Purpose: declares the opaque `strset` type and minimal API for constructing, querying, and exporting a deduplicated string buffer.

- Important symbols: `strset__new/free`, `strset__data`, `strset__data_size`, `strset__find_str`, `strset__add_str`.
- Dependencies: only standard `bool`/`size_t` headers at the interface level.
- Integration role: exposes string-table behavior without leaking storage or hashmap details.
- Risks: API returns integer offsets rather than pointers, so callers must treat results as indices into `strset__data()`; ownership/lifetime remains with the set.
- Study notes: header is intentionally narrow; all interesting semantics are in `strset.c`.
