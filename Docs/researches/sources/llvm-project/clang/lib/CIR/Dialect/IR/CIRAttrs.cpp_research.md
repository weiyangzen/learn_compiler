# Research: sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRAttrs.cpp

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRAttrs.cpp`
- Purpose: implements CIR dialect attribute parsing, printing, verification, and selected utility lookup.
- Important symbols: parsers/printers for record members, integer/float literals, address spaces, constant pointers; verifiers for `ConstRecordAttr`, `OptInfoAttr`, `IntAttr`, `FPAttr`, `CmpThreeWayInfoAttr`, `ConstComplexAttr`, `DataMemberAttr`, `MethodAttr`, `ConstArrayAttr`, `ConstVectorAttr`, `VTableAttr`, `DynamicCastInfoAttr`; utility `getRecordLayout`; `CIRDialect::registerAttributes`.
- Core behavior: enforces structural invariants on CIR attrs, including strong typing of record/array/vector constants, method-pointer encoding rules, and vtable contents restricted to `ConstPtrAttr`/`GlobalViewAttr`. Also provides assembly syntax for attrs with custom formats.
- Dependencies: MLIR dialect implementation/parsing APIs, ptr memory-space interfaces, CIR dialect/type interfaces, generated attr defs, LLVM `TypeSwitch`.
- Integration role: foundational for textual IR round-tripping and for correctness checks on constant/global metadata built by codegen, especially vtables and member pointers.
- Risks: many `LangAddressSpaceAttr`/`TargetAddressSpaceAttr` memory-space interface methods are NYI and currently `llvm_unreachable`, so consumers must avoid triggering them. Parser/verification logic is central and mistakes would corrupt IR invariants globally.
- Study notes: the `VTableAttr` verifier is directly relevant to `CIRGenVTables.cpp`; `ConstArrayAttr` and `ConstRecordAttr` explain how vtable initializers are represented.
