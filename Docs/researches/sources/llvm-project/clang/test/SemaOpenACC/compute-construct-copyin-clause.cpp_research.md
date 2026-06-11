# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyin-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyin-clause.cpp`
Purpose: C++ semantic coverage for compute `copyin`, mirroring the C file but adding templates and NTTP/reference behavior. Key symbols are `TemplUses`, `NTTP`, and `Inst`, with tests for dependent bounds like `Pointer[:t]` and invalid non-reference NTTPs. Integration role: ensures C++ template-dependent expressions remain accepted or diagnosed at the right phase. Risk/study: compare directly with the C file to isolate C++-only defer-to-instantiation behavior.
