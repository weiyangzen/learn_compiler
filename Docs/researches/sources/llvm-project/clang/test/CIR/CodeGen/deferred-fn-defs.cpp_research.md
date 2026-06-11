# Research: sources/llvm-project/clang/test/CIR/CodeGen/deferred-fn-defs.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/deferred-fn-defs.cpp`
Same idea for functions: emit only the called extern decl, used internal function, and used inline member function. The key integration point is pruning bodies for `externNotCalled`, `internalNotCalled`, and `inlineNotCalled` while still producing declarations where needed.
