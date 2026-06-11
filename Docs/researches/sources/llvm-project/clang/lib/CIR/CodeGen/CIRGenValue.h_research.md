# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenValue.h

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenValue.h`
- Purpose: defines lightweight CIR codegen value wrappers for evaluated expressions and storage locations: `RValue`, `LValue`, and `AggValueSlot`.
- Important symbols: `RValue` flavors (`Scalar`, `Complex`, `Aggregate`), `AlignmentSource`, `LValueBaseInfo`, `LValue` variants (`Simple`, `VectorElt`, `BitField`, `ExtVectorElt`, `GlobalReg`, `MatrixElt`, `MatrixRow`), and `AggValueSlot` state bits (`destructed`, `zeroed`, `aliased`, `overlap`).
- Core behavior: `RValue` wraps either an SSA value or aggregate `Address`; `LValue` tracks address, element type, qualifiers, alignment, and special access modes; `AggValueSlot` describes a destination slot for aggregate construction/calls.
- Dependencies: `Address`, AST `QualType`/`Qualifiers`/`CharUnits`, `CIRGenRecordLayout`, MLIR `Value`, and `CIRGenBitFieldInfo`.
- Integration role: these types are the common currency across expression emission, call lowering, aggregate construction, and thunk return handling.
- Risks: union-backed storage and manual flavor tracking make misuse easy if invariants are violated. Several areas remain NYI via `MissingFeatures`, including richer aggregate-slot semantics, ObjC GC, known-non-null addresses.
- Study notes: treat this as foundational infrastructure. `LValue::makeAddr`, `makeVectorElt`, `makeBitfield`, and `AggValueSlot::forAddr/forLValue` are the constructors most relevant to later codegen paths.
