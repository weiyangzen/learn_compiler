# Research: sources/llvm-project/clang/test/CodeGen/cfguard-mechanism.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfguard-mechanism.c`
- Purpose: checks module metadata emitted for Windows Control Flow Guard mechanism selection.
- Important symbols/configuration: `-fwin-cfg-mechanism=automatic|dispatch|check`; the file only defines `void f(void) {}` and inspects module flags.
- Dependencies/integration: validates that Clang adds or omits the `"cfguard-mechanism"` module flag, with `i32 1` for `check`, `i32 2` for `dispatch`, and nothing for `automatic`.
- Risks/study notes: small but ABI-relevant; this is purely module-level codegen state, not function body instrumentation.
