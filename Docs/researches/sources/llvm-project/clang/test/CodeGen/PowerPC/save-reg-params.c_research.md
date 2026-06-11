# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/save-reg-params.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/save-reg-params.c`
Purpose: Checks emission of the `"save-reg-params"` function attribute on AIX when `-msave-reg-params` is enabled.

Important symbols/configuration: Single function `foo`; `SAVE` vs `NOSAVE` prefixes.

Dependencies: Front-end function-attribute emission.

Integration role: Protects an AIX-specific codegen knob that influences prologue behavior.

Risks: Small test, but attribute omissions are silent ABI/codegen regressions.

Study notes: The body is intentionally trivial because only function attributes matter.
