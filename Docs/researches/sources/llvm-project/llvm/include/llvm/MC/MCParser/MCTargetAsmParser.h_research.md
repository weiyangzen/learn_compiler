# Research: sources/llvm-project/llvm/include/llvm/MC/MCParser/MCTargetAsmParser.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCTargetAsmParser.h`
- Purpose and key symbols: target-specific parser/matcher base. It tracks available features and `MCSubtargetInfo`, defines operand-rewrite machinery (`AsmRewrite`, `IntelExpr`), parse tri-state (`ParseStatus`), diagnostics ranking (`DiagnosticPredicate`, `NearMissInfo`), and pure virtual hooks for register parsing, instruction parsing, directive parsing, and match/emission.
- Integration, risks, study notes: this is the main target hook surface above the generic parser. The presence of near-miss machinery and custom operand validation shows that tablegen matching is not enough on its own; targets often need extra predicates, rewrite support, and delayed instruction flushing.
