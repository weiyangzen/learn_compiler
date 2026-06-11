# Research: sources/llvm-project/clang/utils/make-ast-dump-check.sh

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/make-ast-dump-check.sh`
Bash/awk script that rewrites AST-dump tests by regenerating `CHECK` lines from actual output. Important behavior includes skipping builtin `TranslationUnitDecl` noise, normalizing addresses and testdir paths, and loosening location/import details for serialization mode; integration is test-maintenance tooling. Risks are destructive overwrite, reliance on awk/bash quoting behavior, and broad `grep -v "$prefix"` removal that may delete non-FileCheck lines containing the prefix.
