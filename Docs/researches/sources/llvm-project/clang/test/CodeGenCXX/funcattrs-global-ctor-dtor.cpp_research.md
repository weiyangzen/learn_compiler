# Research: sources/llvm-project/clang/test/CodeGenCXX/funcattrs-global-ctor-dtor.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/funcattrs-global-ctor-dtor.cpp`
- Purpose: checks that compiler-generated global ctor/dtor helpers inherit stack protector function attributes.
- Important symbols/config: `-stack-protector 2`; global `A g;`; `CHECK` requires `sspstrong` on `__cxx_global_var_init` and `_GLOBAL__sub_I_...`.
- Dependencies/integration: Darwin x86_64; covers attribute propagation from driver/frontend options into synthetic CodeGen functions.
- Risks/study notes: security/attribute regression rather than language semantics.
