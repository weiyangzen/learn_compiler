# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool.c`
Purpose: Tests equality comparison results for vector bool and vector pixel operands in GCC/mixed compatibility modes.

Important symbols/configuration: Functions return vector types from `a == b`; checks expect elementwise compare plus sign-extension of `<N x i1>` to the destination vector element type. `xl` mode is expected to error.

Dependencies: Generic vector compare lowering.

Integration role: Confirms that in these modes, `==` on vector bool/pixel yields a vector mask value, not a scalar condition.

Risks: Mode split is the main risk. Error behavior for XL is as important as successful lowering for GCC/mixed.

Study notes: This file complements the ternary tests: same operator, but here the result remains vector-shaped.
