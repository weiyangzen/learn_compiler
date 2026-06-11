# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-errors.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-errors.c`
Purpose: syntax-only negative tests for argument validation on RVV configuration builtins. It confirms range checking for both SEW-like and LMUL-like immediate operands.

Important symbols/configuration: the tested builtins are `__builtin_rvv_vsetvli` and `__builtin_rvv_vsetvlimax`; expected diagnostics cover invalid values `7`, `-1`, `4`, and `8`. The visible rules are “argument value ... outside the valid range [0, 3]” and “LMUL argument must be in the range [0,3] or [5,7]”.

Dependencies/integration role: this is pure frontend semantic validation under `-fsyntax-only -verify`. It protects constant-immediate checking before IR generation.

Risks/study notes: because some bad values come from signed literals passed to unsigned contexts, the test also implicitly locks down Clang’s constant-folded diagnostic formatting, e.g. `18446744073709551615`. This is a good reference for the accepted encoded LMUL space.
