# Research: sources/llvm-project/llvm/include/llvm/Support/TargetOpcodes.def

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/TargetOpcodes.def`
Purpose: macro-driven master list of target-independent machine/generic opcodes. Important configuration mechanism is X-macro expansion via `HANDLE_TARGET_OPCODE` and `HANDLE_TARGET_OPCODE_MARKER`, with no include guard by design. Integration role: central enum/source-of-truth shared across codegen, GlobalISel, debug pseudo-ops, patchpoints, statepoints, and other target-independent instruction forms. Risks/study notes: comments document semantic contracts for many opcodes; consumers must keep this file synchronized with `Target.td`; markers define opcode ranges such as pre-isel generic instructions and atomicrmw subsets, which downstream code may depend on numerically.
