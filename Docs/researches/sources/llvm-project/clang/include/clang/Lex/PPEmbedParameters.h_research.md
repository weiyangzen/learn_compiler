# Research: sources/llvm-project/clang/include/clang/Lex/PPEmbedParameters.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/PPEmbedParameters.h`

- **Purpose:** Models parsed `#embed` parameters after lexing, separating standardized parameters (`limit`, `prefix`, `suffix`, `if_empty`) from Clang extension `clang::offset`.
- **Important symbols / deps:** Each parameter type subclasses `PPDirectiveParameter` and stores either numeric payload (`Offset`, `Limit`) or token sequences (`SmallVector<Token, 2>`). `LexEmbedParametersResult` aggregates optionals for each recognized parameter plus `UnrecognizedParams`, with helpers `PrefixTokenCount()` and `SuffixTokenCount()`.
- **Integration / risks / study notes:** `Preprocessor::LexEmbedParameters` and embed-related callbacks consume this structure, so it is the ABI between low-level parsing and directive handling. Token-sequence parameters preserve raw preprocessing tokens rather than semantic values, which is important for replay/emission but pushes interpretation complexity downstream. Multiple parameters are represented independently; validation of duplicates/conflicts is not visible here.
