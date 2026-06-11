# Research: sources/llvm-project/clang/test/Analysis/temp-obj-dtors-cfg-output.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/temp-obj-dtors-cfg-output.cpp`
Purpose: very large FileCheck specification for CFG construction differences between warning CFG vs analyzer CFG, `cfg-rich-constructors` on/off, and C++98 vs C++11. Key symbols are tiny classes with conversions/destructors (`A`, `B`, `C`, `D`, `NoReturn`) and many small functions that induce temporaries in binary ops, conditionals, copy-init, reference binding, elision, and noreturn destructor paths. Integration role: this is the structural ground truth for how temporary constructors/destructors are represented in CFG blocks, including block IDs and statement ordering. Risks are CFG shape regressions, destructor sequencing bugs, and divergence between Sema-warning and analyzer-specific CFG flavors.
