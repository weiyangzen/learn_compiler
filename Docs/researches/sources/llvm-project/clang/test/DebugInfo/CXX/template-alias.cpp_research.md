# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-alias.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-alias.cpp`
Tests `-gtemplate-alias` emission of `DW_TAG_template_alias` for a simple alias template `A = X<B, C>`, and how the alias/base names vary with simple/mangled/full template-name policies. The integration seam is between alias template AST info and debug metadata (`extraData` template params); fallback behavior without the flag is ordinary typedef emission.
