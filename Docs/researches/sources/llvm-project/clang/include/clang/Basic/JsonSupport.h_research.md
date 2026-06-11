# Research: sources/llvm-project/clang/include/clang/Basic/JsonSupport.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/JsonSupport.h`
- Purpose: inline helpers for formatting strings and source locations into JSON-ish output.
- Important symbols: `Indent`, `JsonFormat`, and `printSourceLocationAsJson`.
- Dependencies: `SourceManager`, `SourceLocation`, LLVM path utilities/raw streams, and string algorithms like `llvm::erase`.
- Integration role: utility layer for diagnostics/tools that want lightweight JSON emission without a full JSON library dependency.
- Risks: `JsonFormat` is manual escaping logic, not a general JSON serializer. It trims input, removes newlines entirely, and only escapes backslashes and double quotes; callers should not assume full JSON correctness for arbitrary Unicode/control characters. Returning `"null"` for empty input is semantic, not literal empty-string preservation.
- Study notes: `printSourceLocationAsJson` handles macro expansions by nesting expansion and spelling locations, which is the most semantically important behavior here.
