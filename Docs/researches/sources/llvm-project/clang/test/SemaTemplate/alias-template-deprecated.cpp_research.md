# Research: sources/llvm-project/clang/test/SemaTemplate/alias-template-deprecated.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-deprecated.cpp`
Checks that deprecation attributes on alias templates, alias instantiations, and typedefs are diagnosed at each use site. `UsingWithAttr`, `UsingInstWithAttr`, `TDWithAttr`, `UsingTDWithAttr`, and C++11/C++14 attribute spellings are exercised in declarations, function parameters, nested template arguments, member access, and temporary creation. Integration role is attribute propagation on alias types; risk is under-reporting or over-reporting deprecation when aliases chain.
