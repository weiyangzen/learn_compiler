# Research: sources/linux/tools/lib/bpf/btf_iter.c

## Purpose

`btf_iter.c` provides a small iterator over selected `__u32` fields inside a BTF type record. It supports iterating either type-id references or string-offset references, letting other code rewrite or inspect BTF records generically without hard-coding each BTF kind at every call site.

## Important APIs/Data Structures

- `btf_field_iter_init(struct btf_field_iter *it, struct btf_type *t, enum btf_field_iter_kind iter_kind)` configures iteration for a single BTF type and either ID or string fields.
- `btf_field_iter_next(struct btf_field_iter *it)` returns the next mutable `__u32 *` field or `NULL` when iteration is complete.
- `struct btf_field_iter`, `struct btf_field_desc`, and `enum btf_field_iter_kind` are declared outside this file and consumed here.
- The descriptor tracks top-level offsets in `struct btf_type`, per-member record size, per-member offsets, member index, offset index, and `vlen`.

## Control Flow

Initialization zeroes iteration state, then switches on the requested iteration kind. For `BTF_FIELD_ITER_IDS`, the descriptor includes `type`, array element/index type IDs, struct/union member type IDs, function prototype return/parameter type IDs, and datasec variable type IDs. For `BTF_FIELD_ITER_STRS`, it includes type names plus enum value names, member names, and parameter names where applicable.

`btf_field_iter_next()` first returns top-level fields from the `struct btf_type` portion. Once those are exhausted, it advances to the variable-length member region, steps through each member record by `m_sz`, and returns each requested per-member field offset. Kinds with no relevant fields get an empty descriptor and immediately terminate.

## Dependencies

The file can build in kernel and userspace modes. Kernel mode includes Linux BPF/BTF headers and maps `btf_var_secinfos()` to kernel naming. Userspace mode includes `btf.h` and `libbpf_internal.h`. It relies on BTF layout helpers/macros such as `btf_kind()`, `btf_vlen()`, `btf_array`, `btf_member`, `btf_param`, and `btf_var_secinfo`.

## Integration Points

`btf_relocate.c` uses this iterator to rewrite split-BTF type IDs and string offsets. The generic field descriptor also makes the code suitable for other BTF transformation or validation paths in either kernel or userspace builds.

## Risks

The offsets must exactly match the ABI layout of each BTF kind. Missing a new BTF kind or a new field-bearing record means relocation or rewriting code can silently leave stale IDs or string offsets. The iterator returns mutable pointers into the original record, so callers can corrupt BTF if they apply an invalid map. Pointer arithmetic is byte-oriented through `void *`-style use of `it->p`; compiler assumptions around this are inherited from the surrounding C environment.

## Test/Build Signals

Build signals are successful userspace libbpf and in-kernel compilation. Behavioral signals include BTF relocation tests that rewrite every supported BTF kind, negative tests for unknown kinds returning `-EINVAL`, and coverage for empty, scalar, array, composite, function-prototype, datasec, enum, enum64, decl-tag, and type-tag records.
