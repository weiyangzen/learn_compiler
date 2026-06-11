# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/strictfp_builtins.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/strictfp_builtins.c`
- Purpose: verifies strict-FP classification builtins on SystemZ lower to target-specific test-data-class intrinsics when exceptions may trap.
- Important symbols: `test_isnan_*`, `test_isinf_*`, `test_isfinite_*` for `_Float16`, `float`, `double`, `long double`.
- Configuration: `#pragma float_control(except, on)` and `-ffp-exception-behavior=maytrap`.
- Dependencies: `llvm.s390.tdc.f16/f32/f64/f128` intrinsics.
- Integration role: ensures Clang does not expand these builtins through generic comparisons that could violate strict exception semantics.
- Risks: long-double checks depend on exact ABI representation as `fp128` in this test.
- Study notes: the immediate masks `15`, `48`, and `4032` encode the tested FP classes; this file documents those mappings indirectly.
