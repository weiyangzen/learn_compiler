# Research: sources/linux/tools/lib/bpf/btf.h

## Purpose

`btf.h` is libbpf's public BTF interface. It declares constructors, parsers, kernel load/query APIs, type and string lookup helpers, BTF mutation APIs, deduplication/relocation/permutation controls, BTF dumping APIs, and inline accessors for kernel UAPI BTF records. It is the contract applications use while `btf.c` supplies most behavior.

## Important APIs and Data Structures

- Section-name constants define ELF integration points: `BTF_ELF_SEC`, `BTF_EXT_ELF_SEC`, `BTF_BASE_ELF_SEC`, and `MAPS_ELF_SEC`.
- Opaque handles include `struct btf`, `struct btf_ext`, `struct btf_dump`, and forward declarations for `struct btf_type` and `struct bpf_object`.
- `enum btf_endianness` represents little- and big-endian target encodings for BTF and `.BTF.ext`.
- Creation and parsing APIs include `btf__new()`, `btf__new_split()`, `btf__new_empty()`, `btf__new_empty_split()`, `btf__new_empty_opts()`, `btf__parse()`, raw/ELF-specific parse variants, and kernel loading helpers.
- `struct btf_new_opts`, `struct btf_dedup_opts`, `struct btf_permute_opts`, `struct btf_dump_opts`, `struct btf_dump_emit_type_decl_opts`, and `struct btf_dump_type_data_opts` use libbpf's size-tagged options pattern for ABI extension.
- Inspection APIs expose type counts, base BTF, type lookup, pointer size, endianness, size/alignment resolution, FD state, raw data, and string lookup.
- Mutation APIs cover adding strings, copying types/BTFs, constructing scalar/reference/composite/enum/function/variable/datasection/tag types, and deduplicating or relocating existing BTF.
- Inline helpers include `btf_kind()`, `btf_vlen()`, `btf_kflag()`, kind predicates, enum compatibility helpers, integer metadata accessors, and typed payload accessors such as `btf_array()`, `btf_members()`, `btf_params()`, `btf_var()`, `btf_var_secinfos()`, and `btf_decl_tag()`.

## Control Flow

Callers normally create a `struct btf` by parsing raw bytes, parsing a file path, loading vmlinux/module BTF, loading a kernel BTF by ID, or starting with an empty object. Split-BTF constructors and parsers accept a base BTF, after which type IDs below the split object's start ID resolve through that base.

Builder-style flows create an empty object, add strings and types, then serialize with `btf__raw_data()` or load with `btf__load_into_kernel()`. Composite APIs are order-sensitive: callers add a struct or union before adding fields, an enum before values, a function prototype before parameters, and a datasection before variable section records.

Dedup, relocation, and permutation APIs mutate existing BTF and optionally coordinate with `.BTF.ext`. Dump APIs construct a `btf_dump` object with a caller-provided printf callback and then emit C declarations or formatted data for specific type IDs.

Inline accessors are zero-allocation helpers over the packed UAPI `struct btf_type` layout. They derive kind/vlen/kflag from `info`, then cast payload memory immediately following `struct btf_type` to the appropriate kind-specific record.

## Dependencies

The header depends on `<stdarg.h>`, `<stdbool.h>`, `<linux/btf.h>`, `<linux/types.h>`, and `libbpf_common.h`. It relies on kernel UAPI macros such as `BTF_INFO_KIND`, `BTF_INFO_VLEN`, `BTF_INFO_KFLAG`, `BTF_INT_ENCODING`, `BTF_MEMBER_BIT_OFFSET`, and related BTF record types.

For compatibility with older system kernel headers, it defines BTF kind constants that might be missing from `<linux/btf.h>`, including function, variable, datasection, float, declaration tag, type tag, and enum64 constants.

The C++ guard exposes the API with `extern "C"` when included from C++ code. The options structs depend on libbpf's established `.sz` and `*_last_field` pattern.

## Integration Points

`btf.h` is included by libbpf internals, BPF loaders, bpftool-like utilities, and applications that need to inspect, generate, deduplicate, or dump BTF. Its section constants coordinate with ELF object parsing, and its raw-data/kernel APIs coordinate with BPF syscalls implemented elsewhere in libbpf.

The inline helpers are shared by BTF parsing, deduplication, CO-RE relocation, dump formatting, and user code that directly examines `struct btf_type` records. Dump declarations integrate with caller output systems through `btf_dump_printf_fn_t`.

The deprecated or compatibility-facing aliases in the implementation preserve older libbpf callers, while this header presents the stable names. Size-tagged option structs allow new fields to be added without breaking older binaries.

## Risks

The header exposes packed-layout casts, so callers must only pass pointers to complete and correctly sized BTF records. The inline enum64 accessor deliberately avoids relying on a possibly missing system `struct btf_enum64` definition, so any future layout change would require careful compatibility handling.

Builder APIs allow forward type references and perform only limited validation at insertion time; invalid graphs can surface later during sanity checks, raw serialization, or kernel load. Last-type-dependent calls are easy to misuse if the caller interleaves unrelated additions.

Error conventions vary by API family: many constructors return error-encoded pointers unless strict clean-pointer mode changes behavior, while newer option APIs document NULL plus `errno` or negative error codes. Callers need to use `libbpf_get_error()` or check documented returns correctly.

Compatibility definitions for newer BTF kinds protect old build hosts, but they also mean this header must stay synchronized with kernel UAPI numeric assignments. Inline helpers have no runtime guard against unsupported kinds.

## Test and Build Signals

Build signals include successful inclusion from C and C++ translation units, successful compilation against both new and old kernel UAPI headers, and no ABI breakage in size-tagged option structs.

API tests should exercise constructor error handling, split versus non-split type counts, string and type lookup, pointer-size and endianness setters, raw-data export, kernel-load failure paths, and `.BTF.ext` raw-data export.

Builder tests should verify each declared `btf__add_*()` API, order-sensitive additions, forward references, invalid argument rejection, and dedup/relocate/permute option validation. Inline-helper tests should cover all known BTF kinds, enum64 value reconstruction, bitfield offset/size extraction, modifier detection, and kind compatibility for enum versus enum64.

