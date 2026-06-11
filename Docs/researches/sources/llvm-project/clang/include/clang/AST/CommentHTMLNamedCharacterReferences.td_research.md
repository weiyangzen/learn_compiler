# Research: sources/llvm-project/clang/include/clang/AST/CommentHTMLNamedCharacterReferences.td

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentHTMLNamedCharacterReferences.td`
- Purpose: TableGen list of named HTML character references supported in comments.
- Important symbols: `NCR<spelling, codePoint>` records and the explicit entity list (`copy`, `lt`, Greek letters, math symbols, accented letters, etc.).
- Dependencies: intended for generated lookup tables used by comment HTML/entity handling.
- Integration role: backs lexer-side entity decoding such as `&lt;` and Doxygen-compatible named references.
- Risks: explicitly not full HTML5 coverage; there are documented Doxygen-vs-HTML5 divergences (`ygrave`, `Ycirc` note, omitted `Ygrave`); behavior is whitelist-based and case variants are enumerated manually.
- Study notes: comments state the supported set follows Doxygen, not the full HTML standard.
