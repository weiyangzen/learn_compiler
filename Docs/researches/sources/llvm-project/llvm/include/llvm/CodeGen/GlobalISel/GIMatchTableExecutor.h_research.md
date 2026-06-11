# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GIMatchTableExecutor.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GIMatchTableExecutor.h`
- Purpose: declares the bytecode format and execution engine for GlobalISel match tables used by selectors and combiners.
- Important symbols: long opcode enum describes matcher predicates (`GIM_*`) and render/actions (`GIR_*`); `MatcherState` stores recorded instructions, temp regs, named operands, temp types, and complex renderers; `ExecInfoTy` bundles generated per-target tables/functions; `executeMatchTable` interprets the table.
- Dependencies/integration: depends on MIR/LLT infrastructure, target instruction/register-bank info, optional coverage/value-tracking/profile-size inputs, and target-generated overrides for predicates/custom actions.
- Risks/study notes: this is ABI-like internal infrastructure for TableGen-emitted code, so enum/value stability matters; match tables use compact byte encodings plus fast ULEB decoding; many virtual hooks are intentionally unreachable unless generated subclasses provide them.
