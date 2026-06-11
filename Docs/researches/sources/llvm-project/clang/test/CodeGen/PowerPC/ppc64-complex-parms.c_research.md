# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-parms.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-parms.c`
Purpose: Verifies PowerPC64 parameter ABI for `_Complex` scalar types, including IBM and IEEE quad variants.

Important symbols/configuration: `foo_*` functions accept `_Complex` values and extract the real part; `bar_*` functions materialize complex literals and call them. `TEST_F128` gates `__float128` coverage.

Dependencies: Complex builtins/operators, declarations `crealf`, `creal`, `creall`, optionally `crealf128`.

Integration role: Confirms that complex parameters are flattened into two scalar arguments of the element type in IR.

Risks: Type spelling and target long-double mode matter. IBM long double and `__ibm128` intentionally share `ppc_fp128` handling here.

Study notes: Caller-side tests are as important as callee signatures: they show literal construction in temporary `{T,T}` aggregates before argument extraction.
