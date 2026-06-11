# Research: sources/llvm-project/clang/test/CodeGen/noduplicate-cxx11-test.cpp

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/noduplicate-cxx11-test.cpp`
Purpose: ensures C++11 `[[clang::noduplicate]]` survives into IR as the `noduplicate` function attribute.  
Important symbols/configuration: `noduplicatedfun` and `main`; comment notes original bug lived in Sema but manifested as missing CodeGen attributes.  
Dependencies/integration: attribute parsing/semantic attachment through to LLVM function attributes.  
Risks/study notes: minimal test, useful as a direct source-to-IR attribute mapping example.
