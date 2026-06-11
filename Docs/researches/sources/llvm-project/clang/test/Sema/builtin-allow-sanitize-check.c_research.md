# Research: sources/llvm-project/clang/test/Sema/builtin-allow-sanitize-check.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-allow-sanitize-check.c`
Purpose: validates `__builtin_allow_sanitize_check` names and signature. It checks missing args, non-literal args, unsupported sanitizer names, accepted known names, and `__has_builtin` availability. Integration role: ensures sanitizer-name parsing is explicit and target-independent.
