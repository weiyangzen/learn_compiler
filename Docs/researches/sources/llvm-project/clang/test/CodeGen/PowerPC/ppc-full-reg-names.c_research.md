# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-full-reg-names.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-full-reg-names.c`
This is a driver-option forwarding test rather than a codegen test. It checks that `-mregnames` appears in `clang -###` output and `-mno-regnames` suppresses it for `powerpc64le-unknown-linux-gnu -mcpu=pwr8`. The only real integration point is clang driver argument plumbing.
