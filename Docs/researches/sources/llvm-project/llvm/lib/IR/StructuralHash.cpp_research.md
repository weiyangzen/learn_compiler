# Research: sources/llvm-project/llvm/lib/IR/StructuralHash.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/StructuralHash.cpp`
Purpose: computes stable structural hashes for functions, globals, and modules, used for IR change detection and merge-style similarity.

Important symbols/configuration:
- `StructuralHashImpl`: stateful hasher with `Hash`, `DetailedHash`, optional operand-ignore support.
- Header constants: `BlockHeaderHash`, `FunctionHeaderHash`, `GlobalHeaderHash` ensure partition boundaries affect hashes.
- `hashType`, `hashAPInt`, `hashAPFloat`, `hashConstant`, `hashInstruction`: layered hashing primitives.
- `IgnoreOperandFunc`, `IndexInstrMap`, `IndexOperandHashMapType`: support “hash with ignored operands” and capture ignored operand hashes by instruction/operand index.
- Public entry points: `StructuralHash(Function)`, `StructuralHash(GlobalVariable)`, `StructuralHash(Module)`, `StructuralHashWithDifferences`.

Dependencies:
- IR traversal (`Function`, `BasicBlock`, `Instruction`, `Module`).
- Constant taxonomy including globals, constant data strings, `BlockAddress`, `DSOLocalEquivalent`.
- `stable_hash` utilities from the corresponding header.

Integration role:
- For functions, traverses CFG in DFS-like successor order starting at entry, mirroring `FunctionComparator` ordering assumptions.
- Non-detailed mode mainly hashes opcode sequence and high-level function shape.
- Detailed mode includes types, compare predicates, and operand hashes, with optional selective operand elision.

Risks:
- Traversal is order-sensitive to CFG successor ordering, not canonical CFG equivalence.
- Module/global hashing is intentionally shallow in places; global values often hash by name rather than full initializer structure.
- Some constant kinds are skipped “for simplicity”, so semantic differences may be ignored.
- `IndexInstruction` numbering depends on encounter order, which is stable for a given traversal but not canonical across structurally equivalent reorderings.

Study notes:
- There are effectively two products here: coarse structural hashing and “hash plus ignored-operand evidence”.
- The comments explain the design target well: this is not a semantic equivalence proof, it is a practical structural fingerprint.
