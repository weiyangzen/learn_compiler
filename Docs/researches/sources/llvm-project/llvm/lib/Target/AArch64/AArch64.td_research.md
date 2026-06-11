# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64.td

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64.td`
- Purpose: root TableGen target description for AArch64, assembling includes, target-wide definitions, unsupported-feature groupings, asm parser/writer variants, and the `Target` definition.
- Important symbols/configuration: includes feature, FMV, register, register-bank, calling convention, schedule, instruction, predicate, combine, processor, and perf-counter `.td` files; `defm : RemapAllTargetPseudoPointerOperands<GPR64sp>;` applies pseudo-pointer remapping; `AArch64Unsupported` and derived defs aggregate feature predicates for schedule models; `GenericAsmParserVariant` and `AppleAsmParserVariant` define tokenizer/break rules; `GenericAsmWriter` and `AppleAsmWriter` configure MC asm writers; `def AArch64 : Target` binds instruction set, parser variants, writers, and register renaming support.
- Dependencies: depends on many included AArch64 `.td` fragments plus target-independent `llvm/Target/Target.td`.
- Integration role: this is the central TableGen composition point for the AArch64 target; generated register/instruction/scheduling/parser/printer artifacts flow from this graph.
- Risks: feature-negation groups such as `SVEUnsupported`/`SMEUnsupported` are cumulative via `!listconcat`, so ordering and maintenance errors can affect scheduling model gating broadly; behavior lives mostly in included files, not locally.
- Study notes: read this first to understand the target’s TableGen topology, then dive into the included fragments relevant to registers, instructions, or schedules.
