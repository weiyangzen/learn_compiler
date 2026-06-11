# Research: sources/llvm-project/clang/test/AST/spurious-regparm.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/spurious-regparm.c`
ARM CMSE regression ensuring function-pointer attributes do not pick up a spurious `regparm 0`. The entire check is negative (`CHECK-NOT: regparm 0`) on a typedef using `cmse_nonsecure_call`; this is a targeted ABI-attribute dump test.
