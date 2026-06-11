# Research: sources/libbpf/include/uapi/linux/btf.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/btf.h`
Purpose: UAPI definition of BTF binary format layout, type records, and per-kind trailing payload structures. This is a core ABI for libbpf’s type introspection, CO-RE relocation support, and kernel/user BTF exchange.

Important symbols/configuration: `BTF_MAGIC`, `BTF_VERSION`, `struct btf_header`, `struct btf_type`, kind extraction macros (`BTF_INFO_KIND/VLEN/KFLAG`), kind enum `BTF_KIND_*`, and trailing record structs like `btf_enum`, `btf_array`, `btf_member`, `btf_param`, `btf_var`, `btf_var_secinfo`, `btf_decl_tag`, `btf_enum64`. Hard limits are encoded via `BTF_MAX_TYPE`, `BTF_MAX_NAME_OFFSET`, `BTF_MAX_VLEN`.

Dependencies/integration: depends only on `<linux/types.h>`. Layout comments explicitly document when extra records follow `struct btf_type`, which is essential for any parser or serializer.

Risks/study notes: this is layout-sensitive ABI code; wrong interpretation of `info`, `kind_flag`, or trailing payload counts will corrupt parsing. `struct btf_decl_tag` indentation is inconsistent but semantically irrelevant. Study the distinction between `size` vs `type` union usage per kind and the bitfield encoding for `BTF_KIND_INT` and member offsets.
