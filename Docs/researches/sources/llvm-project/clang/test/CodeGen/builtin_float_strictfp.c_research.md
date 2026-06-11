# Research: sources/llvm-project/clang/test/CodeGen/builtin_float_strictfp.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_float_strictfp.c`
Strict-FP counterpart to the previous file, using `#pragma float_control(except, on)` and `-ffp-exception-behavior=maytrap`. The important symbols are constrained `fpext`/`fcmp` intrinsics with `metadata !"fpexcept.strict"`; this guards that per-AST exception mode overrides the command-line default during builtin lowering.
