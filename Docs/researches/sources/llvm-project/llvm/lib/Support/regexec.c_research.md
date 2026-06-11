# Research: sources/llvm-project/llvm/lib/Support/regexec.c

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regexec.c`
- Purpose: wraps execution entrypoint `llvm_regexec` and instantiates two engine variants from `regengine.inc`.
- Important symbols/config: first inclusion builds the “small” engine using a `long` bitset (`states1`); second inclusion builds the “large” engine using heap-backed byte arrays; `llvm_regexec` chooses between `smatcher` and `lmatcher` based on `g->nstates` and `REG_LARGE`.
- Dependencies/integration: consumes compiled `re_guts` from `llvm_regcomp`; relies on `regex2.h` magic values and on macro-specialized versions of all engine functions from `regengine.inc`.
- Risks/study notes: there is an explicit `FIXME` that the small engine assumes `states` is `long`; correctness depends on `g->nstates <= CHAR_BIT*sizeof(long)` for that path; non-debug builds mask `eflags` down to a small supported subset before execution.
