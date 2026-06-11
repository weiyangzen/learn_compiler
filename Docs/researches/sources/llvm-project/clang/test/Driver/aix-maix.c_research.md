# Research: sources/llvm-project/clang/test/Driver/aix-maix.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-maix.c`
Purpose: checks GCC-compat AIX bitmode options `-maix64` and `-maix32` rewrite the target appropriately on AIX, and are rejected on non-AIX. Important checks are `Target: powerpc-ibm-aix` vs `powerpc64-ibm-aix` and the broad `ERROR` match. Study note: the error check is intentionally loose (`unsupported option '-maix`) and not a full string match.
