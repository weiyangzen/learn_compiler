# Research: sources/llvm-project/clang/test/CodeGen/AArch64/strictfp-builtins.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/strictfp-builtins.c`
Purpose: verifies that builtin lowering under strict FP exception control uses AST-level exception behavior rather than only the global command-line default.

Important symbols/configuration: `#pragma float_control(except, on)` and `-ffp-exception-behavior=maytrap` are the central setup. The macro `P(n,args)` wraps `__builtin_*` calls and forwards results to `printf` through helper `p`. Checked builtins are `isinf`, `isfinite`, and `isnan` on `long double`, lowering via `llvm.is.fpclass.f128`.

Dependencies/integration role: depends on Clang’s builtin lowering, constrained/strict FP metadata propagation, and AArch64 long-double IR typing (`fp128` here). It acts as a regression test around frontend metadata plumbing.

Risks: narrow builtin set; it verifies selected IR calls and call attributes, not the full constrained intrinsic space. Long-double representation differences on other targets are out of scope.

Study notes: the interesting point is that classification builtins become `llvm.is.fpclass.*` even in strict-FP context, and the test is mainly about preserving the right exception-mode attributes on surrounding calls.
