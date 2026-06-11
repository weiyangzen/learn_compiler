# Research: sources/llvm-project/llvm/lib/IR/DebugInfoMetadata.cpp

Source group: `group-006348-291164f5ff06`
Grouped report: `Docs/researches/groups/group-006348-291164f5ff06_research.md`

## `sources/llvm-project/llvm/lib/IR/DebugInfoMetadata.cpp`
- Purpose: implements the concrete debug metadata node classes and most of their factory/validation/manipulation logic, including `DILocation` merge behavior and `DIExpression` semantics.
- Important symbols:
  - Global options: `EnableFSDiscriminator`, `PickMergedSourceLocations`.
  - `DILocation::getImpl`, `getMergedLocation`, `encodeDiscriminator`, `decodeDiscriminator`.
  - Metadata factories for most node kinds: `DIFile`, `DICompileUnit`, `DISubprogram`, `DICompositeType`, `DIDerivedType`, `DIBasicType`, `DISubrange`, `DIMacro`, `DIImportedEntity`, etc.
  - `DICompositeType::{buildODRType,getODRType,getODRTypeIfExists}`: ODR uniquing and forward-decl patch-up.
  - `DIExpression`: validation, classification (`isImplicit`, `isComplex`, `isSingleLocationExpression`), rewriting helpers, fragment helpers, offset extraction, constant folding, fragment intersection math.
  - `DIArgList`: uniqued variadic-location container with metadata tracking and RAUW-on-collision behavior.
- Dependencies:
  - Uses `LLVMContextImpl` uniquing tables directly.
  - Depends on DWARF enums/opcodes from `llvm/BinaryFormat/Dwarf.h`.
  - Interacts with IR values/types via `ValueAsMetadata`, `ConstantAsMetadata`, `Function`, `IntrinsicInst`, `PoisonValue`.
- Integration role:
  - This is the backing implementation for nearly every debug metadata object exposed through IR and the C++ APIs.
  - `DILocation` merge semantics directly influence instruction location merging in optimizations and debug preservation.
  - `DIExpression` utilities are used by debug assignment/value tracking to reason about fragments, offsets, stack values, and variadic operands.
- Risks and edge cases:
  - Many invariants are assert-only: canonical `MDString`s, operand shapes, storage-kind restrictions, tag-specific accessors.
  - Columns are truncated to 16 bits by `adjustColumn`; overflow becomes unknown column `0`.
  - `DICompileUnit` and `DIAssignID` explicitly cannot be uniqued.
  - `DIExpression::isValid` recognizes only a bounded opcode set and has strict placement rules for `DW_OP_stack_value`, `DW_OP_LLVM_fragment`, and entry values.
  - `createFragmentExpression` refuses to split values across arithmetic it cannot model safely.
  - `DILocation::getMergedLocation` can collapse to line `0:0` when scopes are irreconcilable; with `PickMergedSourceLocations`, it instead picks one deterministic original location.
- Study notes:
  - The `DEFINE_GETIMPL_*` macros hide a consistent pattern: uniquing lookup, optional early return, then placement-new storage in context-owned folding sets.
  - ODR type handling mutates an existing distinct forward declaration in place once a full definition arrives.
  - `DIArgList::handleChangedOperand` is unusual: after operand mutation it may RAUW itself with an already-existing uniqued arg list and delete the current node.
