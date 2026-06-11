# Research: sources/llvm-project/clang/test/FixIt/fixit-c++11.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-c++11.cpp`
Large C++11-era diagnostic recovery/fix-it suite spanning explicit conversions, alias-declaration syntax, missing semicolons, scoped-enum elaboration, lambda captures, literal operators, misplaced ellipses, malformed template-template parameters, missing semicolons after declarations, `constexpr` data members, deprecated `register`, and qualifier placement after virtual specifiers. Integration is `-verify`, then copy/apply `-fixit`, then rebuild cleanly. Risk/study note: it is broad rather than deep, so it guards many parser recovery paths with intentionally eclectic examples.
