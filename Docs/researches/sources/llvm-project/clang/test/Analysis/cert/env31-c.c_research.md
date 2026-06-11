# Research: sources/llvm-project/clang/test/Analysis/cert/env31-c.c

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/cert/env31-c.c`
Purpose: tests `security.cert.env.InvalidPtr` invalidation of `main`’s environment pointer after environment-mutating calls. Important setup uses macro `ENV_INVALIDATING_CALL` to run the same body against `putenv`, `_putenv_s`, `_wputenv_s`, `setenv`, and `unsetenv`. Integration role: verifies interprocedural invalidation, note emission, and distinction between function calls with/without bodies. Risks/study notes: `fn_with_body(e)` is intentionally allowed to show invalid-pointer diagnostics are suppressed when the callee body is analyzable.
