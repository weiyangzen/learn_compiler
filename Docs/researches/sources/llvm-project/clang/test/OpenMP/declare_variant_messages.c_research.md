# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_messages.c

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_messages.c`
- Purpose: exhaustive C parser/sema negative coverage for `declare variant`.
- Important symbols/config: malformed directive syntax, bad context sets/selectors/properties, invalid scores, non-constant score/condition expressions, construct-set syntax errors, non-function applications, multiple declarations after pragma, incompatible prototypes/calling conventions/return types, after-use/after-definition warnings, self-variant rejection, target-specific-attribute incompatibility, unknown ISA warnings, and unsupported nested-context combinations.
- Dependencies/integration: dual-version verification (`omp50` vs `omp51`) and Windows target.
- Risks/study notes: this is one of the primary diagnostic spec conformance files; many warnings intentionally recover and continue, so it also documents parser error-recovery behavior.
