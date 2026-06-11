# Research: sources/llvm-project/llvm/include/llvm/IR/Constants.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Constants.h`
- Declares the concrete constant hierarchy: operand-free `ConstantData`, scalars like `ConstantInt`/`ConstantByte`/`ConstantFP`, aggregate forms, pointer/null/token/target-none constants, wrappers like `BlockAddress`, `DSOLocalEquivalent`, `NoCFIValue`, `ConstantPtrAuth`, symbolic `ConstantExpr`, and special values `UndefValue`/`PoisonValue`.
- A major theme is structural uniquing plus type-specialized factory APIs. Most classes hide constructors, expose `get(...)` factories, and implement `destroyConstantImpl()` / `handleOperandChangeImpl()` for cache maintenance and rebuild-on-change semantics.
- `ConstantDataSequential`, `ConstantDataArray`, and `ConstantDataVector` are storage-optimized for dense raw bytes and expose string/raw-data accessors, element extraction, and splat detection without operand lists.
- `ConstantExpr` is the symbolic constant-IR layer: it stores an instruction opcode in subclass data and exposes builders for arithmetic, casts, GEP, vector ops, identities/absorbers, operand replacement, and conversion to a real `Instruction`.
- ABI/security/tooling-relevant special wrappers include `BlockAddress` for taking basic-block addresses, `DSOLocalEquivalent` and `NoCFIValue` for linkage/CFI-sensitive lowering, and `ConstantPtrAuth` for pointer authentication schema encoding.
- Risks/study notes: this header is dense and highly coupled to type system, uniquing tables, and constant folding; `ConstantByte` and `ByteType` are notable nonstandard additions relative to classic LLVM layouts, and many APIs may return other constant subclasses instead of the named one after folding/canonicalization.
