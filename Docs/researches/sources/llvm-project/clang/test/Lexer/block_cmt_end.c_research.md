# Research: sources/llvm-project/clang/test/Lexer/block_cmt_end.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/block_cmt_end.c`
Purpose: stress test for block-comment termination with escaped newlines and trigraphs. Important symbols/config: mixes `/*/ */`, malformed comment endings, warnings for escaped newline / separated-by-space / trigraph-ended comment, and a multiple-splice regression (`PR50456`). Dependencies/integration: requires `-ftrigraphs` and `-verify`; checks both preprocessing output and parser recovery. Risks/study notes: comment-end recognition after splicing is notoriously order-sensitive.
