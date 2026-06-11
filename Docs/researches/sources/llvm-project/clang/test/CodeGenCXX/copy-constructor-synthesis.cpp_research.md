# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis.cpp`
Large synthesized-copy-ctor test across bases, members, bitfields, arrays, unions, reference members, default-argument temporaries, and polymorphic/bitfield classes. Key types are `X`, `XM`, namespace `PR6628`, and `rdar13816940::A`; the integration role is recursive special-member synthesis, with order, vptr, and default-arg cleanup bugs the main risks.
