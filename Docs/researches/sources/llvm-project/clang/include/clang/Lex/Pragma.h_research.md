# Research: sources/llvm-project/clang/include/clang/Lex/Pragma.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/Pragma.h`

- **Purpose:** Declares the registration and dispatch framework for pragma handling.
- **Important symbols / deps:** `PragmaIntroducerKind`/`PragmaIntroducer` encode whether a pragma came from `#pragma`, `_Pragma`, or `__pragma`. `PragmaHandler` is the abstract handler interface; `EmptyPragmaHandler` ignores pragmas; `PragmaNamespace` provides hierarchical dispatch via `llvm::StringMap<std::unique_ptr<PragmaHandler>>`; `prepare_PragmaString` destringizes `_Pragma` input per C11 rules.
- **Integration / risks / study notes:** `Preprocessor` owns a top-level `PragmaNamespace` and installs/removes handlers dynamically, including plugin handlers. Ownership is transferred into `PragmaNamespace`, so handler lifetime is managed by registration. Exact matching/fallback behavior depends on `FindHandler` and null-name handlers, which are declared here but implemented elsewhere.
