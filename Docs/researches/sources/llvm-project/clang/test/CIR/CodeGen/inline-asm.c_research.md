# Research: sources/llvm-project/clang/test/CIR/CodeGen/inline-asm.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-asm.c`
- Purpose: extensive coverage of CIR inline asm lowering: module asm, empty asm, memory/register constraints, tied operands, multiple outputs, function/address operands, named operands/modifiers, clobbers, and special constraints.
- Important symbols: file-scope `__asm__("foo*")` module asm plus functions `empty1`..`empty6`, `add1`..`add5`, `mov`, `t1`..`t34` (with some skipped cases).
- Dependencies/integration: centered on `cir.asm` op shape: `out`, `in`, `in_out`, constraint strings, side-effect flags, struct return packing, and later LLVM inline-asm calls.
- Risks/study notes: one of the densest ABI/IR-surface tests in this set. Comments document intentional CIR-vs-classic differences such as extra allocas and a possible classic-codegen sign/zero-extension bug in `t11`/`t24`.
