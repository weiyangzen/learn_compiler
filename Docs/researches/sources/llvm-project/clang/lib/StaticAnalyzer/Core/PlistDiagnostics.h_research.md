# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/PlistDiagnostics.h

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/PlistDiagnostics.h`
- Purpose: declares the internal factory `createPlistDiagnosticConsumerImpl`.
- Important symbols/config:
  - Function takes `PathDiagnosticConsumerOptions`, output path, `Preprocessor`, CTU context, macro expansion context, and multi-file support flag.
- Dependencies:
  - `CrossTranslationUnit.h`, `Preprocessor.h`, `PathDiagnosticConsumers.h`.
- Integration role:
  - Shared declaration used by HTML/plist combined emitters and plist-only setup.
- Risks:
  - None beyond interface drift between header and implementation.
- Study notes:
  - This is the internal constructor-level API; higher-level public creation helpers live in the `.cpp`.
