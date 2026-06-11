# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-clause-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-clause-ast.cpp`
Purpose: AST-shape regression test for compute constructs on `parallel`, `serial`, and `kernels`; it runs with `-ast-dump`, repeats through PCH, and checks clause nodes plus instantiated-template lowering. Important symbols are `NormalFunc`, `TemplFunc`, `InstTy`, and `Instantiate`, covering `default`, `if`, `self`, and many `reduction` operators; dependencies are Clang OpenACC AST dumping and `FileCheck`. Integration role: proves both dependent and instantiated clause expressions are preserved in AST form. Risks/study notes: very brittle to dump ordering/spelling, and it is a good map of which clause expressions stay dependent vs become implicit casts or resolved member calls.
