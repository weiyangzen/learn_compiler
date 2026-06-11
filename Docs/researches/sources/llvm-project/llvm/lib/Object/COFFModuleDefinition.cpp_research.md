# Research: sources/llvm-project/llvm/lib/Object/COFFModuleDefinition.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/Object/COFFModuleDefinition.cpp`
- Purpose: lexer/parser for Windows `.def` module-definition files, producing `COFFModuleDefinition`.
- Important symbols: `Lexer`, `Parser`, token `Kind`, `isDecorated`, `parseExport`, `parseNumbers`, `parseName`, `parseVersion`, and public `parseCOFFModuleDefinition`.
- Dependencies/integration: feeds import-library generation and export processing by turning DEF syntax into `COFFShortExport`/module metadata.
- Risks/study notes: parsing is intentionally lightweight and directive-driven, with many semantics encoded inline. Decoration/underscore policy is architecture- and MinGW-dependent, so i386 cases deserve careful study when debugging symbol-name mismatches.
