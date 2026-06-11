# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKY.td

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKY.td`
Purpose: the main TableGen description of the CSKY target. Important content: a very large feature/predicate matrix, processor-model hierarchy, inclusion of register/calling-conv/instr descriptions, parser/writer defs, and final `Target` definition. Integration role: drives most generated assembler, instruction, register, subtarget, and scheduling artifacts used elsewhere in this subset. Risks/study: feature composition is extensive and layered, so predicate drift or CPU-feature conflicts are a real maintenance risk; study the processor-model class inheritance and feature bundles before reading generated code.
