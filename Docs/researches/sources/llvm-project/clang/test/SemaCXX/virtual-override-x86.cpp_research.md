# Research: sources/llvm-project/clang/test/SemaCXX/virtual-override-x86.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtual-override-x86.cpp`
Purpose: x86 Win32 counterpart validating that calling convention is part of override compatibility when the target supports those conventions. Important symbols mirror the x64 file; `B::f` and `F::g` intentionally mismatch `A::f`/`E::g`. Integration role: ABI-aware virtual override checking. Study note: implicit member default `thiscall` explains why `D::f()` is accepted without an explicit attribute.
