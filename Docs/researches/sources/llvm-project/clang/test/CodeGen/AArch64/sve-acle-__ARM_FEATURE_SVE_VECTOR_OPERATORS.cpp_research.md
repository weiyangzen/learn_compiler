# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-acle-__ARM_FEATURE_SVE_VECTOR_OPERATORS.cpp

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-acle-__ARM_FEATURE_SVE_VECTOR_OPERATORS.cpp`
Purpose: C++ companion to the previous file, focused on type properties, operator overloading-like expression behavior, and cross-ABI calls with fixed-length SVE types.

Important symbols/configuration: same `-mvscale-min/max` matrix and `arm_sve.h` dependency. It uses `static_assert` for `sizeof`/`alignof`, defines fixed-length SVE typedefs, tests `auto f(vec x, vec y) { return x + y; }`, and verifies calls from VLST arguments into GNU vector function parameters at both narrow and wide widths.

Dependencies/integration role: depends on C++ type system integration for VLSTs, operator support under `__ARM_FEATURE_SVE_VECTOR_OPERATORS`, and ABI lowering for function parameters/results. It complements the C test by proving the same rules in C++ syntax and mangling.

Risks: width-sensitive ABI behavior again matters; at 128 bits arguments can remain direct, while wider forms spill through temporaries. Template/mangling complexity is not explored beyond basic function signatures.

Study notes: `test01`/`test02` are good for the invariants Clang promises about fixed-length SVE types; `f` shows arithmetic produces a VLST result; `g` shows when ABI compatibility with GNU vectors stops being register-direct.
