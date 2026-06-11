# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures-eh.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures-eh.cpp`
Exception-handling cleanup test for init-captures, including partially constructed lambdas, capture expressions that throw, `noexcept` temp materialization, and active cleanup flags. Key functions are `f`, `g`, `h`, and types `S` and `T`; the main risk is double destruction or missed lambda/capture cleanup on exceptional exits.
