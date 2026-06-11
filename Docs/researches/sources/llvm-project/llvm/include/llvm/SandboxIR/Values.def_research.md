# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Values.def

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Values.def`
Purpose: generated registry of SandboxIR `ClassID`s, opcode mappings, and wrapper class names.

Important symbols/configuration: defines `DEF_VALUE`, `DEF_USER`, `DEF_CONST`, `DEF_INSTR`, `OP`, and `OPCODES` entries. It lists core values/constants and all instruction classes/opcodes, including multi-opcode families like unary ops, binary ops, and casts.

Dependencies: included by multiple headers to generate enums, friends, and classof logic. It is also chained via `ValuesDefFilesList.def` with specialization-specific def files.

Integration role: single source of truth for wrapper taxonomy and opcode enumeration. Many switch statements and friend lists depend on it.

Risks: there appears to be a visible inconsistency: `DEF_INSTR(ICmp, OP(ICmp), FCmpInst)` and `DEF_INSTR(FCmp, OP(FCmp), ICmpInst)` look swapped relative to class names. If intentional, it needs explanation elsewhere; if accidental, it would poison type registration and opcode/class mapping. Any edit here has broad generated impact.

Study notes: read this file alongside `Instruction::Opcode` generation and `Value::ClassID` generation to understand how wrapper identity is assigned.
