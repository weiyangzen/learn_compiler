# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite.c`
Purpose: positive debug-info test for `btf_decl_tag` on struct declarations/definitions, including tags split across forward declarations and trailing definition attributes. Important symbols are `t1`-`t4` and `foo`-`foo4`; checks focus on `!DICompositeType(... annotations: ...)`. Integration role is DWARF/BTF metadata attachment on composite types; risks are losing merged tags across separate declarations or attaching them to the wrong definition site.
