# Research: sources/llvm-project/clang/lib/CodeGen/ABIInfo.cpp

Source group: `group-004870-f1a4ba5c6b3f`
Grouped report: `Docs/researches/groups/group-004870-f1a4ba5c6b3f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ABIInfo.cpp`
- Purpose: shared, target-independent implementations for `ABIInfo` and `SwiftABIInfo`.
- Important symbols: `ABIInfo::isHomogeneousAggregate`, `isPromotableIntegerTypeForABI`, `getNaturalAlignIndirect`, `appendAttributeMangling`, `getOptimalVectorMemoryType`, and `SwiftABIInfo::occupiesMoreThan` / `shouldPassIndirectly`.
- Dependencies: `CodeGenTypes`, `CGCXXABI`, AST layout/type queries, target parsing/priorities, LLVM type utilities.
- Integration role: this is core non-CIR CodeGen ABI infrastructure. It decides default ABI classification properties that target-specific ABI implementations inherit or override.
- Risks: several methods are intentionally stubby defaults (`EmitMSVAArg` ignored, `createCoercedLoad` returns `nullptr`, `createCoercedStore` no-op, Arm64EC vararg classification `llvm_unreachable`). Callers must rely on target overrides where needed.
- Study notes: `isHomogeneousAggregate` is the densest logic here; it recursively inspects arrays, C++ bases, fields, unions, empty records, and padding, and is central to ABI decisions on many targets.
