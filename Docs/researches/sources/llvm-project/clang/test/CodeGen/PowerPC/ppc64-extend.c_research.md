# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-extend.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-extend.c`
Purpose: Checks sign/zero extension attributes on ppc64 integer parameters and returns.

Important symbols/configuration: `f1`/`f2` test `signext` vs `zeroext` on `int`/`unsigned int` params; `f3`/`f4` do the same for returns.

Dependencies: None beyond target ABI lowering.

Integration role: Guards IR ABI attributes that matter for interop and call lowering.

Risks: Small file, but extension attributes are easy to drop during refactors and can cause ABI mismatches.

Study notes: This is purely about function signature annotations, not body code.
