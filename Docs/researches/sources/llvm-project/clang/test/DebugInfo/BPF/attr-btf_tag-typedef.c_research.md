# Research: sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_tag-typedef.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_tag-typedef.c`
Purpose: verifies BTF declaration-tag annotations on typedef debug metadata. Key symbols are `__tag1`, typedefs `__s` and `__u`, and the expected `annotations: !{!"btf_decl_tag","tag1"}` on `!DIDerivedType`. Integration role: BPF-oriented debug annotation emission.
