# Research: sources/linux/tools/lib/bpf/btf_relocate.c

## Purpose

`btf_relocate.c` relocates split BTF that was built against a distilled base BTF so it can instead reference a real base BTF. On success, it rewrites split-BTF type IDs and string offsets, maps distilled base IDs to actual base IDs, and resets the split BTF object's base pointer to the supplied base BTF.

## Important APIs/Data Structures

- Public API: `btf_relocate(struct btf *btf, const struct btf *base_btf, __u32 **id_map)`.
- `struct btf_relocate` carries the split BTF, target base BTF, distilled base BTF, type counts, string lengths, an ID map, and a string-offset map.
- `struct btf_name_info` is a sortable/searchable tuple of name, optional size requirement, size, and BTF ID.
- `BTF_IS_EMBEDDED` is a temporary sentinel in `id_map` for distilled base composite types embedded into split-BTF composites and therefore requiring size-compatible matching.

## Control Flow

`btf_relocate()` rejects missing or identical base BTFs, derives type and string counts, allocates `id_map` and `str_map`, validates that the distilled base contains only named int/float/enum/struct/union/FWD types, and pre-maps split-BTF IDs by shifting them from distilled-base numbering to real-base numbering.

`btf_relocate_map_distilled_base()` builds a sorted array of distilled base names, marks embedded composite distilled IDs, counts duplicate composite names in the real base BTF, then scans real base types to find compatible distilled entries. Matching uses name, sometimes size, kind compatibility, enum/enum64 rules, FWD struct/union compatibility, integer encoding, and embedded composite size checks. It records both ID and string-offset mappings and finally verifies every distilled base type was mapped.

After mapping, `btf_relocate()` rewrites all split-BTF type-ID fields with `btf_relocate_rewrite_type_id()`, rewrites split-BTF string offsets with `btf_relocate_rewrite_strs()`, and calls `btf_set_base_btf()` on success. If requested, ownership of the finished `id_map` is returned to the caller; otherwise temporary maps are freed.

## Dependencies

The file is dual-use for kernel and userspace. Kernel mode maps libbpf-style BTF APIs to kernel BTF functions and allocation/sort helpers. Userspace mode includes `btf.h`, `bpf.h`, `libbpf.h`, and `libbpf_internal.h`. It relies heavily on `btf_field_iter_init()` and `btf_field_iter_next()` from `btf_iter.c` to find mutable ID and string fields.

## Integration Points

This code integrates with split-BTF loading flows where object-local types have been compiled with a compact or distilled base but need to run against the system's real base BTF. It depends on libbpf BTF accessors, warning output, and base-BTF mutation semantics. The optional `id_map` provides a post-relocation map for callers that need to translate old split-BTF IDs to final IDs.

## Risks

Name-and-size matching can be ambiguous if the real base BTF has multiple compatible same-name same-size types. The code treats such cases as errors rather than guessing, which is correct but can reject unusual BTFs. Embedded composite detection must follow modifiers and arrays but stop at pointers; mistakes there can permit invalid layout embedding. String relocation assumes offsets below `dist_str_len` belong to distilled base strings and later offsets can be shifted by the string-length delta. The warning in `btf_relocate_rewrite_strs()` appears to pass the mapped `off` value, which is zero in the failure branch, to `btf__str_by_offset()` instead of the original string offset.

## Test/Build Signals

Build signals include successful userspace and kernel-mode compilation. Runtime signals include relocation tests for split BTF with duplicate names, embedded structs/unions, FWDs, integer encoding mismatches, enum/enum64 compatibility, anonymous distilled-base rejection, unmapped distilled types, string offset rewriting, and caller-owned `id_map` behavior.
