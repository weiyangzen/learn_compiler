# Research: sources/llvm-project/clang/test/Analysis/unconditional-va_arg.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unconditional-va_arg.c`
- `Purpose:` Tests `optin.core.UnconditionalVAArg`, which warns when `va_arg()` is always reached from the start of a variadic function.
- `Key symbols/config:` Covers direct use, multiple `va_arg` calls, conditional returns, constant conditions, caller-side state splits, noreturn helpers, unknown calls, wrapped helpers, and mixed `va_list` ownership cases.
- `Dependencies/integration:` Uses `system-header-simulator-for-valist.h` and text output on both Hexagon and x86_64.
- `Risks/study notes:` The file documents checker limits: it only follows one path, reports only the first unconditional `va_arg`, and may miss or overapproximate behavior around helper calls.
