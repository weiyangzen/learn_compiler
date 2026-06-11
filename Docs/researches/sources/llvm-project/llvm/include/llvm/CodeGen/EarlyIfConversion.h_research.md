# Research: sources/llvm-project/llvm/include/llvm/CodeGen/EarlyIfConversion.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/EarlyIfConversion.h`
- Purpose: declares a machine pass for early if-conversion.
- Important symbols: `EarlyIfConverterPass` is an `OptionalPassInfoMixin` with a `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies/integration: new-PM machine pass, likely used before later scheduling/branch optimizations.
- Risks/study notes: no transformation policy is visible here; implementation must be consulted for profitability heuristics and analysis invalidation.
