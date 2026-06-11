# Research: sources/llvm-project/llvm/lib/TableGen/TGParser.h

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/TableGen/TGParser.h`
- Purpose: declares parser-side data structures and the `TGParser` interface used to turn token streams into `RecordKeeper` state.
- Important symbols/configuration: `LetMode` and `LetModeAndName` model `let`, `let append`, and `let prepend`; `LetRecord` stores pending top-level/group let bindings; `RecordsEntry` is a tagged holder for `Record`, `ForeachLoop`, assertion, or dump; `ForeachLoop`, `DefsetRecord`, and `MultiClass` capture deferred parse products; `TGVarScope` models nested local/record/loop/multiclass scopes.
- Dependencies: includes `TGLexer.h`, `llvm/TableGen/Error.h`, and `llvm/TableGen/Record.h`; parser methods are built around `Init`, `RecTy`, `Record`, `RecordKeeper`, `ArgumentInit`, `MapResolver`, and source locations.
- Integration role: this header is the boundary between lexer/input management and parser/semantic logic. It exposes the parser entrypoint (`ParseFile`), scope push/pop helpers, and all private parse/semantic helpers used by `TGParser.cpp`.
- Risks: API shape shows substantial parser statefulness (`LetStack`, `Loops`, `CurMultiClass`, `CurScope`, `Defsets`), so correctness depends on matched push/pop and stack discipline; `ParseOptionalBitList` is declared here but not shown in this subset, so callers should not assume it is active based on this file alone.
- Study notes: the class layout cleanly separates semantic helpers from parser helpers; the `IDParseMode` enum is key to understanding when unresolved identifiers are legal during parsing.
