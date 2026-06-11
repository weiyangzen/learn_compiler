# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex.cpp`
- Purpose: broad end-to-end suite for complex-number codegen in CIR: globals, initialization forms, builtin creation, `__real__/__imag__`, comparison, arrays, templates, `_Generic`, varargs, atomics, function ABI-adjacent cases, scalar interactions, and volatile access.
- Important symbols/config: extensive use of `cir.const_complex`, `cir.complex.create`, `cir.complex.real/imag`, `cir.complex.real_ptr/imag_ptr`, `cir.cmp`, `cir.va_arg`, `cir.copy`, `cir.call`; multiple TODOs explicitly note ABI/calling-convention lowering gaps between CIR-lowered LLVM and OGCG.
- Dependencies: depends on C/C++ complex extensions, GNU imaginary literals, `_Atomic`, `_Float16`, `__builtin_complex`, `__builtin_va_arg`, templates, and default arguments.
- Integration role: this is the main spec-like regression file for how CIR represents complex values before backend lowering and where current lowering intentionally differs from OGCG.
- Risks: very wide surface means brittle maintenance; several tests encode current temporary materialization choices rather than only observable semantics, and ABI TODOs mark known instability.
- Study notes: useful clusters are initialization (`foo`-`foo9`, `foo14`, `foo30`), lvalue/projection ops (`foo10`-`foo13`, `foo31`-`foo36`), comparisons/mixed scalar-complex comparisons (`foo18`-`foo21`, `eq_*`/`ne_*`), and ABI-sensitive calls/returns/default args near the end.
