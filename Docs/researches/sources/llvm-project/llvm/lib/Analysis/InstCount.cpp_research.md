# Research: sources/llvm-project/llvm/lib/Analysis/InstCount.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InstCount.cpp`
- Purpose: counts LLVM IR instructions, basic blocks, and non-external functions, with separate statistic buckets for normal and “pre-optimization” runs.
- Main structure: `InstCount` is an `InstVisitor` that increments global `STATISTIC`s for functions, blocks, and every opcode via `Instruction.def` macro expansion.
- Pass entry: `InstCountPass::run` logs under `DEBUG_TYPE "instcount"` and visits a single function, preserving all analyses.
- Important symbols: `TotalInsts`, `TotalBlocks`, `TotalFuncs`, per-opcode `Num<OPCODE>Inst`, and corresponding `*PreOptimization` versions. Largest-function stats use `updateMax`.
- Dependencies/integration: lightweight instrumentation pass built on `InstVisitor`, `Statistic`, and `Function::getInstructionCount`; useful for metrics/telemetry rather than optimization.
- Risks/study notes: unknown instructions are treated as fatal via `visitInstruction` + `llvm_unreachable`, so correctness depends on `Instruction.def` covering all opcodes. Since stats are global, interpretation depends on pass scheduling and whether the pre-optimization mode is used consistently.
