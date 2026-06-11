# Research: sources/llvm-project/llvm/lib/Remarks/BitstreamRemarkParser.h

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/Remarks/BitstreamRemarkParser.h`
Purpose: declares the parser helper hierarchy for remark bitstreams and the concrete `BitstreamRemarkParser`. Important types are `BitstreamBlockParserHelperBase`, templated `BitstreamBlockParserHelper<Derived>`, `BitstreamMetaParserHelper`, `BitstreamRemarkParserHelper`, `BitstreamParserHelper`, and factory `createBitstreamParserFromMeta`.

Dependencies: `BitstreamReader`, remark container/format/string-table APIs, and LLVM `Error`/`formatv`. Integration role: organizes parsing into reusable block-scoped helpers that share cursor state but isolate per-block validation. Risks/study notes: the CRTP helper expects derived classes to implement record parsing correctly; parser state is spread across `optional` fields and must be reset between remark blocks via `parseNext`.
