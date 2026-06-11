# Research: sources/llvm-project/clang/test/CodeGenCXX/init-invariant.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/init-invariant.cpp`
- Purpose: verifies emission of `llvm.invariant.start` after initialization of globals/statics that become read-only from the optimizer’s perspective.
- Important symbols/config: global `extern const A a = A();`, `A2`, `B` with `mutable`, `C` with non-trivial dtor, scalar `d`, address-space global `d2`, static local in `e()`.
- Dependencies/integration: i686 Linux, `-O1` vs `-O0`; checks different invariant intrinsics for default and addrspace(10) globals.
- Risks/study notes: optimization hint correctness test; key distinction is that mutable members or non-trivial destruction suppress invariance marking.
