# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-private-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-private-clause.cpp`
C++ counterpart to the private-clause validator, adding references, templates, NTTPs, member access via `this`, and dependent array bounds. Important cases: reference parameters are accepted, plain NTTP values are rejected as not being variable references, `auto &NTTP_REF` is accepted, dependent objects/members are allowed, pointer subarrays with explicit lengths are accepted but `Pointer[1:]` is rejected, and `this` itself is accepted as a private item. This integrates OpenACC variable-reference rules with C++ name lookup and template instantiation; study the contrast between accepted dependent member references and rejected value NTTPs.
