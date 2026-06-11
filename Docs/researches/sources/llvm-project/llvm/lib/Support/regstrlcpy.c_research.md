# Research: sources/llvm-project/llvm/lib/Support/regstrlcpy.c

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regstrlcpy.c`
- Purpose: provides `llvm_strlcpy`, an OpenBSD-derived bounded string copy helper used by the regex subsystem.
- Important symbols/config: always NUL-terminates if `siz != 0`, returns full source length, and therefore lets callers detect truncation via `retval >= siz`.
- Dependencies/integration: used by `regerror.c` and `regcomp.c` multichar-set handling (`mcadd`) for safer copying.
- Risks/study notes: behavior matches standard `strlcpy` expectations; this is portability scaffolding, not regex-specific logic.
