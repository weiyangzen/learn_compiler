# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-02.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-02.c`
- Purpose: negative test ensuring Clang rejects inline asm when multiple outputs target the same hard register.
- Important symbols/config: `test_physreg_defs` binds local `l` to `r7` with `register ... __asm__("r7")`; `__asm__("" : "+r"(l), "=r"(l));` must trigger `error: multiple outputs to hard register: r7`.
- Dependencies/integration: requires `systemz-registered-target` and uses `not %clang_cc1` so the test passes only on compilation failure with the expected diagnostic.
- Risks/study notes: guards a front-end validation path rather than emitted IR. If hard-register operand conflict detection changes, this catches silent miscompilation risk.
