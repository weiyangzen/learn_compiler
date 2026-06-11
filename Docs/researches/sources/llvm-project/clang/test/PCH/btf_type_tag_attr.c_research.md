# Research: sources/llvm-project/clang/test/PCH/btf_type_tag_attr.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/btf_type_tag_attr.c`
Purpose: checks `btf_type_tag` attributes on pointee types survive PCH. Important symbol is `int __attribute__((btf_type_tag("tag1"))) __attribute__((btf_type_tag("tag2"))) *p;`. Dependencies/integration: target attribute serialization on AArch64. Risk/study note: multiple stacked tags ensure list ordering is preserved.
