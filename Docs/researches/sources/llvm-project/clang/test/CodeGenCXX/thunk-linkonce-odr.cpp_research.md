# Research: sources/llvm-project/clang/test/CodeGenCXX/thunk-linkonce-odr.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-linkonce-odr.cpp`
Ensures thunks emitted for overriding methods in MI hierarchies use `linkonce_odr` rather than weak linkage. That matters for ODR semantics and linker behavior when multiple equivalent thunks appear across TUs.
