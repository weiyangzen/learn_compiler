# Research: sources/llvm-project/clang/test/Sema/attr-btf_tag.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-btf_tag.c`
Purpose: validates `btf_decl_tag` application sites, arity/type checking, redeclaration merging, and use on structs, fields, variables, functions, parameters, and typedefs. Important symbols are macros `__tag1`..`__invalid`, structs `t1/t2`, globals `g1`..`i1`, function `foo`, typedefs `__u1`/`__t2`, and `convert2`. Dependencies are Linux x86_64 target and DWARF/BTF-aware front-end attribute handling. Integration role: front-end metadata coverage for BTF declaration tags that feed debug/BPF ecosystems. Risks/study notes: enums are explicitly rejected; redeclared tags accumulate across declarations.
