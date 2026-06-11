# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFDirectiveParser.h

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFFDirectiveParser.h`
Declares the parser and generated option IDs. Main items are the `COFF_OPT_*` enum produced from `COFFOptions.inc` and `COFFDirectiveParser::parse`, backed by `BumpPtrAllocator` and `StringSaver` for token storage. Integration role is lightweight: it is the reusable parsing utility consumed by COFF graph building. Study note: the header shows this parser is narrowly scoped to directive parsing rather than general COFF option handling.
