# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.td

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.td`
- Purpose: main AVR instruction set description, including custom SDNodes, operands, predicates, instruction defs, pseudos, aliases, and ISel patterns.
- Important symbols/configuration: defines AVR-specific DAG nodes (`AVRcall`, `AVRcmp`, `AVRbrcond`, shift nodes, `AVRselectcc`, `AVRWrapper`), operand encodings (`memri`, `call_target`, `imm_ldi8`, `relbrtarget_7`), subtarget predicates (`HasJMPCALL`, `SupportsMultiplication`, `HasTinyEncoding`, etc.), and the actual instruction/pseudo inventory.
- Integration role: this is the hub tying frontend DAG nodes from `AVRISelLowering` to machine instructions. Pseudos such as `Select8/16`, `Lsl8/16/32`, `AtomicLoadAdd*`, `CopyZero`, `FRMIDX`, `STDSPQRr`, and many wide ops are later expanded by custom inserters or pseudo-expansion passes.
- Dependencies: builds on `AVRInstrFormats.td`; generated outputs feed `AVRInstrInfo`, `AVRRegisterInfo`, `AVRSelectionDAGInfo`, encoder/decoder tables, and MC layer behavior.
- Risks: many instructions are described as pseudos with semantic patterns that assume later expansion is correct. Backend correctness depends on agreement between these patterns, `AVRISelLowering.cpp`, and pseudo expanders. Comments point to known compromises, e.g. `anyext` using `ZEXT` due to issue `#132203`, and frame-index/store pseudos working around allocator behavior.
- Study notes: treat this as the semantic catalog. Follow a single feature end-to-end: e.g. `AVRlslLoop` DAG node -> `Lsl16` pseudo -> `EmitInstrWithCustomInserter` expansion.
