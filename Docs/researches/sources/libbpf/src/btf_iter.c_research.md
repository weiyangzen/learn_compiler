# Research: sources/libbpf/src/btf_iter.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/btf_iter.c`
Purpose: provides a compact iterator over BTF fields that are type-ID references or string-offset references, abstracting over BTF kind-specific layouts.

Important symbols/configuration:
- `btf_field_iter_init()` selects iteration descriptors for `BTF_FIELD_ITER_IDS` or `BTF_FIELD_ITER_STRS`.
- `struct btf_field_desc` usage is table-driven: per-type fixed offsets in `struct btf_type`, plus per-member offsets/stride for structs, enums, func protos, datasecs, etc.
- `btf_field_iter_next()` walks first the type-level offsets, then per-member offsets.

Dependencies:
- Depends on BTF layout definitions/macros from `btf.h` or kernel headers.
- Used by code that needs generic BTF rewriting without hand-coding each kind.

Integration role:
- Shared utility for relocation/rewrite passes, especially `btf_relocate.c`, where every embedded type ID or string offset must be updated consistently.

Risks:
- Iterator correctness relies on exact packed layout assumptions for BTF records; any change in supported kinds or member structs requires updating descriptors.
- Unsupported/new BTF kinds return `-EINVAL`, so callers must treat this as version-sensitive infrastructure.

Study notes:
- This file is intentionally small but important: it turns BTF rewriting into generic iteration instead of duplicated per-kind mutation code.
- Compare the `IDS` and `STRS` cases side by side; that shows exactly which fields libbpf considers relocatable.
