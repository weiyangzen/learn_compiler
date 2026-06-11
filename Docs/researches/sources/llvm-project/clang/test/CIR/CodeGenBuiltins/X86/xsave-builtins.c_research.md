# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xsave-builtins.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xsave-builtins.c`
- Purpose: verifies XSAVE-family builtins on `x86_64-unknown-linux` with `+xsave +xsaveopt +xsavec +xsaves`, checking CIR, LLVM via CIR, and OGCG lowering.
- Important symbols: `__builtin_ia32_xsave*`, `xrstor*`, `xsaveopt*`, `xsavec*`, `xsaves*`, `xrstors*`, `xgetbv`, and `xsetbv`; `test_xsave` is the fully expanded pattern showing 64-bit mask split into upper/lower 32-bit pieces via right shift and truncation before the intrinsic call.
- Dependencies/integration/risk/study notes: integration point is direct lowering to `llvm.x86.*` intrinsics plus correct ABI handling of the mask argument; later tests intentionally only check intrinsic names once the shared lowering pattern is covered, so regressions are most likely in mask splitting, intrinsic selection, or target-feature gating.
