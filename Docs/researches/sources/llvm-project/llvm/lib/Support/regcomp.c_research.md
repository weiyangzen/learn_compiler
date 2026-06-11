# Research: sources/llvm-project/llvm/lib/Support/regcomp.c

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regcomp.c`
- Purpose: implements `llvm_regcomp`, parsing POSIX BRE/ERE/pure-string regex syntax into the internal strip program (`sop[]`) stored in `re_guts`.
- Important symbols/config: `struct parse` carries parser state; `NPAREN` is hard-limited to 21 slots for remembered captures/backrefs; parser macros (`PEEK`, `EMIT`, `INSERT`, `AHEAD`, etc.) build strip opcodes from `regex2.h`; `DUPMAX`/`REGINFINITY` bound `{m,n}` repetition counts.
- Dependencies/integration: depends on `regex_impl.h` public types/flags, `regex2.h` opcode and `re_guts` layout, and `regutils.h` utilities/assertions; output is consumed by `regexec.c`/`regengine.inc`, while failures unwind through `llvm_regfree`.
- Risks/study notes: byte-oriented ASCII/POSIX tables only; collating/equivalence/multichar support is explicitly incomplete (`mcinvert`, `mccase`, `p_b_eclass`); backrefs above 20 are rejected even if more groups exist; counted repetition expands recursively and can grow strip size/match cost significantly; `findmust` and `categorize` are important optimization passes after parse.
