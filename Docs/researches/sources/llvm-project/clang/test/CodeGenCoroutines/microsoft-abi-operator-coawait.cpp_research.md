# Research: sources/llvm-project/clang/test/CodeGenCoroutines/microsoft-abi-operator-coawait.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/microsoft-abi-operator-coawait.cpp`
- Purpose: MSVC ABI test for member vs free `operator co_await`.
- Key items: `A::operator co_await`, free `operator co_await(B const&)`, function `f`.
- Role/risk/study: ensures mangling/call lowering are correct under Microsoft ABI.
