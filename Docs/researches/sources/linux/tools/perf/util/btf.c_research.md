# Research: sources/linux/tools/perf/util/btf.c

## Purpose
Provides a small helper to find a BTF struct/union member by name.

## Important APIs/data structures
- `__btf_type__find_member_by_name(struct btf *btf, int type_id, const char *member_name)` returns a matching `btf_member` pointer or `NULL`.

## Control flow
The helper fetches the BTF type by id, iterates `btf_members(t)` for `btf_vlen(t)` entries, compares each member name through BTF string offsets, and returns the first match.

## Dependencies
Uses libbpf BTF APIs and `strcmp`.

## Integration points
Used by perf code that needs BTF-driven field discovery without open-coding member iteration.

## Risks
No explicit null/type-kind validation is done before `btf_members(t)`, so callers must pass a valid aggregate type id. Duplicate member names would return the first occurrence.

## Test/build signals
Tests can load a known BTF object/vmlinux BTF and query present and absent members.
