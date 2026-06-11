# Research: sources/llvm-project/llvm/lib/Support/regex2.h

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regex2.h`
- Purpose: defines the internal regex VM format: strip opcodes, character-set representation, and `struct re_guts`.
- Important symbols/config: `sop`/`sopno` encode operators with `OPRMASK`, `OPDMASK`, `OPSHIFT`; opcodes like `OCHAR`, `OPLUS_`, `O_PLUS`, `OCH_`, `OOR1`, `OOR2` define the compiled NFA-like program; `cset` stores bracket classes as columnar bitsets plus optional multichar strings.
- Dependencies/integration: included by compiler/executor/free paths; `re_guts` fields such as `strip`, `sets`, `categories`, `must`, `backrefs`, and `nplus` are filled by `regcomp.c` and consumed by `regexec.c`.
- Risks/study notes: operand space is capped by the 27-bit `OPND` field; representation is single-byte/`char` oriented (`OUT`, `ISWORD`, `catspace[NC]`), so this engine is not Unicode-aware; comments around branching/loop opcodes are essential for understanding `step()` and `dissect()` behavior.
