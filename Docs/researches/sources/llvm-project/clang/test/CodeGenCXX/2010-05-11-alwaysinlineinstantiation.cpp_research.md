# Research: sources/llvm-project/clang/test/CodeGenCXX/2010-05-11-alwaysinlineinstantiation.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2010-05-11-alwaysinlineinstantiation.cpp`
Regression ensuring an `extern template` plus `__always_inline__` constructor does not force constructor emission, while the destructor still appears. Integration role is template instantiation suppression with inline visibility attributes.
