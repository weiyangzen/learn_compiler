# Research: sources/llvm-project/clang/test/Sema/thread_local.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/thread_local.c`
- Purpose: verifies C23 treats `thread_local` and `_Thread_local` as synonyms and still requires block-scope instances to be `static` or `extern`.
- Important symbols/configuration: `func` covers invalid local TLS, valid `static`/`extern` locals, and redeclaration compatibility for global `a`.
- Dependencies/integration: `-std=c23`; unsupported on z/OS.
- Risks/study notes: small but forward-looking standard conformance test, especially around declaration specifier synonym handling.
