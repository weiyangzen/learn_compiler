# Research: sources/linux/tools/include/uapi/linux/btf.h

## Purpose

`btf.h` defines the Binary Type Format UAPI: the serialized type metadata used by BPF loaders, kernels, debuggers, and tooling to describe C-like types, variables, datasections, tags, and enum values.

## Important APIs and Data Structures

Core structures are `struct btf_header`, `struct btf_type`, `struct btf_layout`, `struct btf_enum`, `struct btf_array`, `struct btf_member`, `struct btf_param`, `struct btf_var`, `struct btf_var_secinfo`, `struct btf_decl_tag`, and `struct btf_enum64`. Important constants include `BTF_MAGIC`, `BTF_VERSION`, `BTF_MAX_TYPE`, `BTF_MAX_NAME_OFFSET`, and `BTF_MAX_VLEN`. `BTF_INFO_KIND()`, `BTF_INFO_VLEN()`, `BTF_INFO_KFLAG()`, `BTF_INT_ENCODING()`, `BTF_INT_OFFSET()`, and `BTF_INT_BITS()` decode packed fields.

## Control Flow

The parsing flow is table-driven. A consumer reads `btf_header`, locates type and string sections by offsets relative to the end of the header, then walks `struct btf_type` records. The record kind determines which trailing payload structure follows and how many entries are present.

## Dependencies

The header includes `<linux/types.h>` for fixed-width UAPI integer types. It is otherwise a serialized format definition.

## Integration Points

BPF object loaders, BTF validators, CO-RE relocation tooling, and kernel BTF consumers use these definitions as their binary contract. The kind enum also drives compatibility for newer features such as floats, declaration tags, type tags, and 64-bit enums.

## Risks

Packed `info` and offset fields are easy to decode incorrectly. `kind_flag` changes interpretation for struct/union members and several tag-like kinds. Readers must bounds-check section offsets, vlen counts, name offsets, and trailing payload size to avoid malformed metadata.

## Test and Build Signals

Signals include successful parsing of BTF blobs from BPF objects, correct kind-specific payload sizing, round-trip validation of bitfield offsets, and compatibility tests for old and new kind values.
