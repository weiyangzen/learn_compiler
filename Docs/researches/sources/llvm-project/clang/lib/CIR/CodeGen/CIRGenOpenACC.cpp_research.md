# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACC.cpp

Source group: `group-004864-4f471a122538`
Grouped report: `Docs/researches/groups/group-004864-4f471a122538_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACC.cpp`
Purpose: generic OpenACC expression/data-operand helpers used by CIR function lowering, especially for integer expression normalization and array/member/declref operand decomposition.

Important symbols/configuration:
- `createBound`: builds `mlir::acc::DataBoundsOp` with C/C++ defaults (`startIdx=0`, `stride=1`) plus optional extent/upper bound.
- `emitOpenACCIntExpr`: lowers an OpenACC integer expression via `emitScalarExpr` then normalizes it with `mlir::UnrealizedConversionCastOp` to MLIR integer type matching Clang width/signedness.
- `createOpenACCConstantInt`: creates signless `arith.constant` integers for OpenACC IR construction.
- `getOpenACCDataOperandInfo`: canonicalizes a clause operand into:
  - base pointer value
  - pretty-printed source string
  - original/base types
  - ordered bounds list for array sections/subscripts
  - per-bound element types

Dependencies:
- `CIRGenFunction` scalar/member/declref emission helpers.
- Clang AST nodes like `ArraySectionExpr`, `ArraySubscriptExpr`, `MemberExpr`, `DeclRefExpr`.
- MLIR OpenACC and Arith dialect ops.

Integration role:
- Supplies normalized operand metadata consumed by clause lowering in `CIRGenOpenACCClause.cpp`.
- Encodes OpenACC array section semantics close to AST lowering, keeping clause emitters simpler.

Risks:
- Bound/type tracking depends on correctly peeling nested section/subscript expressions; mistakes would mis-shape OpenACC data operations.
- Uses `UnrealizedConversionCastOp`, so downstream conversions/canonicalization must legalize these.
- Assumes Sema restricts operand forms to a small set; unexpected AST forms would hit casts/assertions.

Study notes:
- Read `getOpenACCDataOperandInfo` with one nested section example in mind; it is the key data-shaping routine for OpenACC data clauses.
