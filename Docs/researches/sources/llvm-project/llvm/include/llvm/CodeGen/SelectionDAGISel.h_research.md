# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGISel.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGISel.h`

- Purpose: declares `SelectionDAGISel`, the common base for SelectionDAG-based instruction selectors, plus legacy/new-pass wrappers.
- Important symbols: `SelectionDAGISel` state (`TM`, `CurDAG`, `FuncInfo`, `SDB`, `BatchAA`, `ORE`, `TLI`, `TII`, `OptLevel`), target hooks (`PreprocessISelDAG`, `PostprocessISelDAG`, `Select`, `SelectInlineAsmMemoryOperand`), and the large `BuiltinOpcodes` matcher VM opcode enum used by tblgen-generated selectors.
- Core machinery: `SelectCodeCommon` interprets matcher tables; helper methods replace/morph DAG nodes, validate node IDs, select builtins like inline asm/stackmaps/patchpoints/freeze/barriers, and drive per-block DAG creation and emission.
- Dependencies: depends on `SelectionDAG`, machine-function pass infrastructure, alias analysis, IR basic blocks, and scheduler types such as `ScheduleDAGSDNodes`.
- Integration role: this is the bridge from lowered/legalized `SelectionDAG` to target machine instructions. Targets subclass it, provide `Select(SDNode*)`, and usually supply tblgen-generated predicate and matcher implementations (`CheckPatternPredicate`, `CheckNodePredicate`, `RunSDNodeXForm`, `getValueTypeForHwMode`, etc.).
- Risks: matcher-table execution is compact but opaque; many methods are intentionally designed for generated code and can be hard to reason about manually. Node ID invariants and chain/glue handling are explicitly maintained during replacements, so incorrect target overrides can corrupt the DAG-to-MI mapping.
- Study notes: separate the handwritten framework from tblgen-generated behavior. The `BuiltinOpcodes`/`OPFL_*` enums are effectively the ABI between generated pattern tables and the runtime selector.
