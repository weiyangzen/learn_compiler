# Research: sources/llvm-project/clang/test/Sema/attr-callback-broken.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-callback-broken.c`
Purpose: negative test matrix for `callback` attribute validation: missing callee, wrong arity, out-of-bounds indices, duplicate attrs, invalid `this` references, variadic callees, self-referential sentinel misuse, unknown names, and name-based argument spellings. Important symbols are the many `too_many_args_*`, `too_few_args_*`, `oob_args_*`, `multiple_cb_*`, `vararg_cb_*`, `varargs_*`, `self_arg_*`, and `unknown_name*` declarations. Dependencies are callback-attribute parser plus function-type introspection and parameter-name lookup. Integration role: protects against malformed callback metadata reaching optimizer/analysis consumers. Risks/study notes: `-1` / `__` sentinel handling is a major source of edge cases; the file documents both positional and named argument spellings.
