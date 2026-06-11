# Research: sources/llvm-project/clang/test/Parser/attr-availability.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/attr-availability.c`
Purpose: parser/sema coverage for the GNU `availability` attribute. It tests ordering and duplication of `introduced` / `deprecated` / `obsoleted` / `unavailable`, message string requirements and encoding-prefix warnings, and a restricted `environment=` parameter for non-C/C++ languages. Integration role is attribute argument parsing and consistency diagnostics.
