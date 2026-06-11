# Research: sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.c`
Purpose: tests `__arithmetic_fence` builtin lowering to `llvm.arithmetic.fence.*` under fast-math/reassociation, plus interactions with `-fprotect-parens`, vectors, complex numbers, and FMA recognition. Important symbols/config: `addit`, `addit1`, optionally `subit`, global `v`, and prefixes `CHECKFAST/CHECKPP/CHECKNP`; integration is frontend FP-expression fencing to limit reassociation/combination. Risks/study notes: the builtin should affect floating-point expressions only; the test explicitly rejects integer fencing and shows how fences block FMA formation.
