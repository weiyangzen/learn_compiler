# Research: sources/llvm-project/llvm/lib/Support/InstructionCost.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/InstructionCost.cpp`
- Purpose/integration: textual formatter for `InstructionCost`, LLVM’s scaled/invalid instruction cost wrapper.
- Key symbols/deps/risks/study notes: `InstructionCost::print()` prints signed whole and fractional parts based on `CostGranularity`, trimming trailing zero decimal digits, or `"Invalid"` when the sentinel invalid state is set. This is presentation-only but important for diagnostics and test stability.
