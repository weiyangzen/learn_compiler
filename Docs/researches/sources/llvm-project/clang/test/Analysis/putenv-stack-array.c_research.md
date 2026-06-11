# Research: sources/llvm-project/clang/test/Analysis/putenv-stack-array.c

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/putenv-stack-array.c`
Purpose: validates `security.PutenvStackArray`, ensuring `putenv` warns when passed automatic-storage arrays that outlive scope. It distinguishes automatic arrays from static, heap, constant, extern, and `main`-stack special cases.

Important symbols/configuration: `test_auto_var`, `test_auto_var_struct`, `test_auto_var_subarray`, and call-through helper `f_test_auto_var_call` are the primary warning cases. `test_static_var`, `test_heap_memory`, `test_constant`, `test_extern`, and `main`/`f_main` are no-warning baselines.

Dependencies/integration role: depends on the generic system-header simulator and analyzer checker for security API modeling. It documents the checker’s storage-duration reasoning and the special exemption for arrays on `main`’s stack.

Risks/study notes: the comments note that even “resetting” an env var after `putenv` is likely still unsafe because other threads may keep references into the original string. Good study cases are the struct-field and subarray examples, which show the checker follows derived pointers back to automatic storage.
