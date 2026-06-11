# Research: sources/llvm-project/clang/test/Index/Inputs/keep-going-template-instantiations.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/keep-going-template-instantiations.h`
Template-instantiation robustness fixture defining `c<T,v>`, alias `d = c<bool,false>`, and `struct foo : public d {}`. It stresses indexer/error-recovery behavior through template alias inheritance.
