# Research: sources/linux/include/uapi/linux/btf.h

## Purpose
This UAPI header specifies the Binary Type Format wire layout used by BPF, kernel type metadata, and user-space introspection tools. It defines the file header, type records, kind values, and trailing payload records for each BTF kind.

## Important APIs/data structures
`struct btf_header` describes offsets and lengths for type, string, and optional layout sections. `struct btf_type` is the common type record with `name_off`, packed `info`, and size/type union. Macros such as `BTF_INFO_KIND`, `BTF_INFO_VLEN`, `BTF_INFO_KFLAG`, `BTF_INT_ENCODING`, `BTF_MEMBER_BITFIELD_SIZE`, and `BTF_MEMBER_BIT_OFFSET` decode packed fields. Important trailing records include `btf_enum`, `btf_enum64`, `btf_array`, `btf_member`, `btf_param`, `btf_var`, `btf_var_secinfo`, and `btf_decl_tag`. The kind enum spans integers, pointers, arrays, structs, unions, enums, typedef/qualifiers, functions, variables, datasecs, floats, tags, and 64-bit enums.

## Control flow
Consumers parse a BTF blob by reading `btf_header`, walking `btf_type` records, using the kind/vlen/kflag bits to determine how much trailing data follows each record, and resolving names through the string section.

## Dependencies
It includes `linux/types.h` for fixed-width integer types. It does not include parser logic; that lives in kernel BTF code and user-space libraries.

## Integration points
This header is central to libbpf, bpftool, BPF verifier type checking, CO-RE relocations, module BTF data, and generated vmlinux BTF metadata. The constants must match producer and consumer encoders exactly.

## Risks
Packed bitfields in `info` and member offsets are easy to decode incorrectly. New BTF kinds require parsers to tolerate unknown or newer records carefully. Offset and type-id limits are ABI constraints that toolchains must enforce before passing data to the kernel.

## Test/build signals
Build signals include compiling BPF tooling and kernel BTF parsers. Runtime tests should parse representative BTF blobs, validate all kind-specific payload sizes, verify string offset bounds, and load BTF through the kernel verifier.
