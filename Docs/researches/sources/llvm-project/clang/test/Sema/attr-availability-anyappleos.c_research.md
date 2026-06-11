# Research: sources/llvm-project/clang/test/Sema/attr-availability-anyappleos.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-anyappleos.c`
Purpose: end-to-end semantic coverage for `availability(anyAppleOS, ...)`, including valid/invalid versions, per-platform inference, overrides by platform-specific attrs, pragma-applied attrs, conflict diagnostics, and call-site warnings/errors across multiple Apple OS families. Important symbols are `f_introduced_*`, `f_deprecated_*`, `f_obsoleted_*`, `f_unavailable`, conflict cases, and `test()`. Dependencies are many Apple triples plus XROS SDK mapping. Integration role: functional spec for the umbrella availability feature and its precedence/merging rules with concrete platforms. Risks/study notes: xros has a special failure mode when inferred iOS availability cannot be mapped, producing unavailability rather than a normal future-version warning.
