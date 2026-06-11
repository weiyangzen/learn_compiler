# Research: sources/llvm-project/clang/test/APINotes/yaml-parse-diags.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/yaml-parse-diags.c`
- Purpose: negative test for APINotes YAML parsing diagnostics.
- Important symbols/config: `-verify`; expected error points into `APINotes.apinotes` for unknown key `Nu llabilityOfRet`.
- Dependencies/integration: includes `BrokenHeaders/SomeBrokenLib.h`.
- Risks/study notes: validates schema-key checking rather than imported AST behavior.
