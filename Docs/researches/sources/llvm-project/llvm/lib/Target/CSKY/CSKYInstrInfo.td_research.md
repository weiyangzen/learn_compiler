# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.td

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.td`
- Purpose: primary TableGen source for 32-bit CSKY instruction selection, operand encoding/decoding, pseudo ops, custom DAG nodes, and many SelectionDAG patterns.
- Important symbols/configuration: defines CSKY-specific SDNodes like `CSKY_CALL`, `CSKY_TAIL`, `CSKY_LOAD_ADDR`, many operand classes (`uimm*`, `simm*`, `oimm*`, `br_symbol`, `constpool_symbol`, `data_symbol`), pattern helpers (`LdPat`, `StPat`, `LdrPat`, `StrPat`), and feature gating through predicates such as `iHasE2`, `iHas2E3`, `iHas3E3r1`, `iHasMP1E2`.
- Dependencies: includes `CSKYInstrFormats.td`, then later includes 16-bit, FPUv1, FPUv2, and alias files; relies on target flags/specifiers from `CSKYII` and fixup names consumed by MC emission/disassembly.
- Integration role: this file is the semantic center of the backend, binding LLVM IR/DAG forms to concrete opcodes, assembler syntax, relocatable symbol operands, and compressed/pseudo instruction expansion entry points.
- Risks: much behavior is implicit in operand predicates and `Pat` ordering; small changes can silently alter instruction selection, relocation choice, or immediate legality. Pseudos like `SPILL_CARRY`, `RESTORE_CARRY`, `LOAD_PAIR`, `STORE_PAIR`, `ISEL32`, and relaxation-facing branch pseudos depend on later C++ lowering/legalization paths.
- Study notes: follow the file in layers: custom SDNodes and xforms first, operand/fixup-bearing symbol classes second, real opcode definitions third, and the pattern section last. The load/store and branch multiclasses are the best map of how CSKY addressing and compare/branch lowering work.
