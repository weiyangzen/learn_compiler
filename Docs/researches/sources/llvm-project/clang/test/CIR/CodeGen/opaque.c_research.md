# Research: sources/llvm-project/clang/test/CIR/CodeGen/opaque.c

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/opaque.c`
Purpose: tests GNU `a ?: b` with `_Complex float` in C mode under LLVM opaque pointers.  
Important symbols/configuration: `foo2` with locals `a`, `b`, `c`; CIR decomposes the complex load into real/imag parts, computes truthiness, then reselects the chosen complex value via `cir.ternary`.  
Dependencies/integration role: verifies CIR’s structured complex ops map cleanly to aggregate LLVM IR even when pointer types are opaque.  
Risks/study notes: OGCG and CIR differ structurally: CIR works at value level, OGCG manually projects/stitches components; both must preserve the GNU “use `a` if nonzero complex” semantics.
