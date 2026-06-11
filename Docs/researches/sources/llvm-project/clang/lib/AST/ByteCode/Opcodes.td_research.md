# Research: sources/llvm-project/clang/lib/AST/ByteCode/Opcodes.td

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Opcodes.td`
This is the schema for the constexpr VM instruction set. It defines primitive VM types, argument transport types, type classes used to generate grouped opcodes, and the full opcode catalog with metadata such as `CanReturn`, `ChangesPC`, `HasCustomEval`, `HasCustomLink`, and `HasGroup`.

Important sections are the primitive `Type` definitions, `ArgType` definitions, `TypeClass` hierarchies, base opcode classes (`Opcode`, `AluOpcode`, `JumpOpcode`, etc.), and the large opcode list covering control flow, stack ops, pointer ops, casts, diagnostics, allocation, bit-casting, and member-pointer manipulation. It is directly consumed by `clang_tablegen` to generate `Opcodes.inc`.

Integration role: this file is the declarative source of truth for bytecode format and much of the interpreter/disassembler scaffolding. Risks/study notes: because many instructions are generated across type classes, one schema change can fan out widely; handwritten implementations marked by `HasCustomEval` must stay synchronized with this spec.
