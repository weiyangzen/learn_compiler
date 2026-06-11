# Research: sources/llvm-project/clang/test/AST/const-fpfeatures.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/const-fpfeatures.cpp`
C++ counterpart to the previous file, with constexpr functions, lambdas, macros, templates, and explicit instantiations under changing rounding modes. It is a broad integration test for rounding mode capture during constant evaluation and template/lambda instantiation; study note: several sections ensure literal rounding is bound at definition/instantiation time rather than call site.
