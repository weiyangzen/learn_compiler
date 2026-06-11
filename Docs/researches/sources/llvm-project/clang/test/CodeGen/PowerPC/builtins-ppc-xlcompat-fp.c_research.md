# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fp.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fp.c`
- Purpose: maps a large family of XL scalar FP helper names and builtin spellings onto generic math intrinsics or PPC intrinsics.
- Important symbols: rounding family `__fric/__frim/__frin/__frip/__friz` and `*s` forms, `__fsel/__fsels`, `__frsqrte/__frsqrtes`, `__fsqrt/__fsqrts`, plus matching `__builtin_ppc_*` wrappers.
- Dependencies/config: external scalar globals; Linux LE Power8 and AIX Power7 coverage.
- Integration role: ensures PPC frontend exposes XL naming without inventing distinct semantics; many lower directly to generic LLVM math intrinsics.
- Risks/study notes: the file shows where lowering stays target-neutral (`ceil`, `floor`, `round`, `trunc`, `sqrt`) versus PPC-specific (`fsel`, reciprocal-sqrt estimate).
