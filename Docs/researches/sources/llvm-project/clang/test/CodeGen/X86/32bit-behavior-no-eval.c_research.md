# Research: sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior-no-eval.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior-no-eval.c`
- Purpose/config: X86 floating-point evaluation test for 32-bit Windows without explicit `-ffp-eval-method`, run with SSE enabled, SSE disabled, and SSE-disabled plus `-ffast-math`. `addit` is checked for plain `fadd float` and for fast-math flags under the fast-math run.
- Integration/risks/study notes: The file isolates default evaluation behavior from the explicit-eval-method test next to it. Study note: despite SSE toggles, this case expects float-domain evaluation unless fast-math metadata changes the IR flags.
