# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-ms-friend.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ms-friend.cpp`
Purpose: tests MS ABI treatment of friend functions carrying `dllexport`. It confirms a non-template friend defined inside a class (`friend1`) is emitted and exported, while friend function templates or friends defined inside class templates (`friend2`/`friend3`/`friend4`) are not emitted here.

Important symbols are `FuncFriend1`, `FuncFriend2`, and `FuncFriend3<T>::Inner`. Dependency is the `%ms_abi_triple` + `-fms-extensions` codegen path. Integration role: guards a subtle emission rule boundary between ordinary inline friend definitions and templated friend contexts. Risk/study note: this test is intentionally negative-heavy; failures usually mean over-eager emission rather than mangling issues.
