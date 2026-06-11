# Research: sources/llvm-project/clang/test/CIR/CodeGen/alignment.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/alignment.c`
- Purpose: checks global alignment emission for explicit `aligned` attributes and default large-array alignment.
- Key symbols: `a`, union `b`, and `test5[1024]`; expected alignments are `32`, `32`, and `16`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM output on `x86_64-unknown-linux-gnu`.
- Integration role: exercises CIR global lowering for attributed globals and target-default alignment calculation.
- Risks/study notes: `test5` shows target ABI alignment still matters without explicit attributes; file notes missing compound literal coverage, so alignment behavior there is not validated yet.
