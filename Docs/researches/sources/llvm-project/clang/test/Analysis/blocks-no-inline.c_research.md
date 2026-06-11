# Research: sources/llvm-project/clang/test/Analysis/blocks-no-inline.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/blocks-no-inline.c`
Purpose: checks block/closure behavior when interprocedural analysis is disabled. Key symbols/config: `__block int i`, immediately invoked blocks, captured const globals/locals/statics, `ipa=none`, `-fblocks`, `clang_analyzer_eval`. Integration role: shows non-inlined blocks still invalidate mutable captures while preserving known constants. Risk/study note: expectations differ materially from inlined mode by design.
