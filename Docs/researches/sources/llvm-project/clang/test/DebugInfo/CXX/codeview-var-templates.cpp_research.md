# Research: sources/llvm-project/clang/test/DebugInfo/CXX/codeview-var-templates.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-var-templates.cpp`
Purpose: regression that variable templates/static data member templates do not emit unwanted static-member debug info on MSVC. Key symbols are `TestImplicit::size_var`, `TestSpecialization::sdm`, `TestPartial::d`, and globals `gv1/gv2/c`. Integration role: suppressing template static-member bloat in CodeView.
