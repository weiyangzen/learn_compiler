# Research: sources/llvm-project/clang/lib/CodeGen/SwiftCallingConv.cpp

Source group: `group-004893-6a2de655c162`
Grouped report: `Docs/researches/groups/group-004893-6a2de655c162_research.md`

## `sources/llvm-project/clang/lib/CodeGen/SwiftCallingConv.cpp`
Purpose: implements Clang CodeGen lowering for the Swift calling convention by decomposing C/C++/LLVM types into ABI-relevant storage components, then classifying returns/arguments as ignored, direct, expanded/coerced, or indirect.

Important symbols/configuration:
- `SwiftAggLowering` is the core layout builder. `addTypedData(...)` recursively decomposes records, arrays, complex numbers, atomics, member pointers, vectors, integers, and bit-fields into `Entries` covering byte ranges plus an LLVM scalar/vector type or `nullptr` for opaque storage.
- `addEntry`, `splitVectorEntry`, `finish`, `enumerateComponents`, `getCoerceAndExpandTypes`, and `shouldPassIndirectly` form the main pipeline: collect overlapping typed ranges, resolve conflicts, merge/opaque problematic regions, chunk opaque data into integer-sized units, then synthesize coercion/expansion types.
- ABI helpers defer target policy to `SwiftABIInfo` via `getSwiftABIInfo`, including `shouldPassIndirectly`, `isLegalVectorType`, and `isSwiftErrorInRegister`.
- Legality/alignment rules are centralized in `isLegalIntegerType`, `isLegalVectorType`, `splitLegalVectorType`, `legalizeVectorType`, `getMaximumVoluntaryIntegerSize`, and `getNaturalAlignment`.
- `classifyType`, `classifyReturnType`, `classifyArgumentType`, and `computeABIInfo` are the public classification entry points used to populate `CGFunctionInfo`.

Dependencies:
- Uses `CodeGenModule`, `ABIArgInfo`, `CGFunctionInfo`, `TargetCodeGenInfo`, `SwiftABIInfo`, AST layout APIs (`ASTRecordLayout`, `RecordDecl`, `FieldDecl`, `ComplexType`, etc.), and LLVM IR types/layout queries.
- Record passing decisions partially rely on semantic info from `RecordDecl::canPassInRegisters()` in `mustPassRecordIndirectly`.

Integration role:
- Sits between Clang AST type information and the final LLVM ABI argument description for Swift-call functions.
- Converts mixed-language aggregates into a stable ABI surface that target-specific Swift ABI hooks can reason about.
- Handles special cases where source-language aggregates do not map cleanly to legal LLVM register types.

Risks:
- Overlap/conflict resolution in `addEntry` is subtle; unions, misaligned fields, and mixed vector/scalar overlays can force entries opaque, which may affect register passing decisions.
- `getCommonType` intentionally merges some integer/pointer/vector cases heuristically; this is ABI-sensitive and could hide target-specific distinctions.
- `getNaturalAlignment` uses rounded-up store size rather than ABI alignment, assuming Swift’s rules tolerate that; changes in target ABI expectations could break this assumption.
- Vector legalization assumes fixed vectors and comments explicitly assume no multiple vector register sets; that is a portability constraint.

Study notes:
- Read `finish()` carefully: it is the normalization step that turns partially typed storage into chunked integer units and explains why opaque ranges can still be expanded safely.
- `getCoerceAndExpandTypes()` distinguishes a padding-preserving coercion struct from an unpadded expansion type; that dual result is central to `ABIArgInfo::getCoerceAndExpand`.
- The file’s design is “target hooks + generic aggregate decomposition”: target-specific policy is deliberately narrow, while most complexity lives in generic byte-range bookkeeping.
