# Research: sources/llvm-project/llvm/include/llvm/Target/GlobalISel/SelectionDAGCompat.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/GlobalISel/SelectionDAGCompat.td`
- Purpose: compatibility layer that lets GlobalISel reuse SelectionDAG pattern descriptions by declaring equivalences between generic GlobalISel instructions and SelectionDAG nodes/pattern helpers.
- Important symbols/configuration: `GINodeEquiv<Instruction, SDNode>` is the core mapping record. Its knobs capture mismatches between the two worlds: atomic vs non-atomic MMO checks, load/store specialization (`IfSignExtend`, `IfZeroExtend`, `IfFPExtend`, `IfFPTrunc`), compare opcode split (`IfFloatingPoint`), and convergent intrinsic split (`IfConvergent`). `GIComplexPatternEquiv` and `GISDNodeXFormEquiv` map SelectionDAG `ComplexPattern`/`SDNodeXForm` to GlobalISel-side equivalents.
- Dependencies: depends on generic opcodes (`G_*`), SelectionDAG node defs (`add`, `setcc`, `ld`, `atomic_load`, etc.), and target-independent GlobalISel helper classes from the included Target/GlobalISel `.td` files.
- Integration role: used by the GlobalISel selector importer to translate SelectionDAG patterns into GlobalISel matcher tables without requiring manual target-specific GlobalISel patterns for every opcode.
- Risks: many mappings are not 1:1. Loads/stores and compares have explicit special-case fields because SelectionDAG overloads concepts that GlobalISel splits into separate opcodes or MMO state; incorrect equivalence metadata would produce imported patterns with wrong semantics.
- Study notes: the bulk of the file is a declarative opcode map. The most important records are the special cases for `G_LOAD`, `G_STORE`, `G_ICMP`, and intrinsic forms, since they show where importer logic must branch.
