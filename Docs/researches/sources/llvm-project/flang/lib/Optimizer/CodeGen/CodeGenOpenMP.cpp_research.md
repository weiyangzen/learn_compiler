# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/CodeGenOpenMP.cpp

## Purpose

`CodeGenOpenMP.cpp` adds Flang-specific OpenMP-to-LLVM conversion patterns that the generic OpenMP dialect lowering cannot handle because it does not understand FIR types. Its main job is to convert OpenMP operations that carry FIR descriptors, FIR character strings, private allocation types, target allocations, and mapper types into LLVM-compatible forms while preserving OpenMP dialect structure.

## Important APIs and Data Structures

- Public population API: `fir::populateOpenMPFIRToLLVMConversionPatterns(const LLVMTypeConverter &, mlir::RewritePatternSet &)`.
- Pattern base: `OpenMPFIROpConversion<OpType>`, a thin subclass of `mlir::ConvertOpToLLVMPattern` that exposes the Flang `LLVMTypeConverter`.
- `MapInfoOpConversion` rewrites `mlir::omp::MapInfoOp` result types and type attributes, including special handling for FIR descriptors and fixed-length character strings.
- `PrivateClauseOpConversion` rewrites `mlir::omp::PrivateClauseOp` allocation type, using real descriptor struct types for `fir.box`.
- `TargetAllocMemOpConversion` rewrites `mlir::omp::TargetAllocMemOp` allocation type parameters into a byte-size allocation.
- `DeclareMapperOpConversion` converts `mlir::omp::DeclareMapperOp` mapped type through FIR-aware type conversion.
- Helper `convertObjectType()` preserves `fir.box` as an LLVM descriptor struct rather than a descriptor pointer when an actual object type is required.

## Control Flow

The population function registers four specific conversion patterns. During full conversion, each pattern mutates or replaces its OpenMP operation in place with LLVM-converted types.

`MapInfoOpConversion` first converts result types, then walks all attributes. Type attributes describing FIR descriptors become lowered descriptor structs. Static FIR character strings are canonicalized by converting the string element type and, on the host pass, appending a synthetic `omp.map_bounds` operation for the innermost character array length. This makes fixed-length character scalars and arrays look like ordinary arrays to later OpenMP LLVM lowering. Device-pass modules skip the extra bounds because device lowering does not use them.

`PrivateClauseOpConversion` converts private allocation types. For `fir.box`, it uses `convertBoxTypeAsStruct()` and computes rank from the boxed sequence element; assumed-rank privatization is explicitly unsupported. Non-box types use the converted adaptor type.

`TargetAllocMemOpConversion` computes an allocation size in bytes from the lowered object type, scales it by FIR allocation scale and dynamic extents, adjusts the integer width to the malloc/index ABI width, then mutates the OpenMP op to allocate `i8` with the computed size as its sole type parameter. `DeclareMapperOpConversion` simply replaces the mapper type with the FIR-aware converted object type.

## Dependencies

The file depends on Flang builder utilities, low-level intrinsic helpers, FIR dialect ops/types, FIR context, fatal-error support, internal names, type utilities, `CodeGen.h`, `CodeGenOpenMP.h`, and `TypeConverter.h`. It also uses MLIR LLVM conversion infrastructure, LLVM dialect operations, OpenMP dialect operations and interfaces, dialect conversion, and FIR allocation-size helpers such as `fir::computeElementDistance()` and `fir::genAllocationScaleSize()`.

## Integration Points

`CodeGen.cpp` invokes `populateOpenMPFIRToLLVMConversionPatterns()` after generic OpenMP conversion pattern population, giving these patterns a chance to override type handling for selected OpenMP operations. The conversions integrate FIR descriptor layout with OpenMP map/private/target allocation lowering. `MapInfoOpConversion` also integrates with `mlir::omp::OffloadModuleInterface` to distinguish host and target-device modules when deciding whether to synthesize map bounds for character strings.

## Risks

The OpenMP conversions are type-sensitive and rely on matching FIR descriptor semantics with OpenMP lowering expectations. Character string map bounds are synthesized only for static length; dynamic LEN characters are a TODO. Device-pass behavior intentionally skips map bounds, so host/device asymmetry is expected but fragile. Assumed-rank `fir.box` privatization and target allocation of derived types with length parameters are unsupported. Allocation-size computation must remain consistent with data layout, index width, FIR allocation scale, and dynamic extent operands.

## Test and Build Signals

Build signals include successful compilation with OpenMP dialect conversion headers and FIR type converter access. Test signals should include OpenMP map lowering for allocatable descriptors, fixed-length character scalars and arrays, host versus target-device map-info behavior, private clauses for scalar and boxed arrays, target allocations with dynamic extents, and declare mapper type conversion. Negative tests should cover assumed-rank private boxes and derived types with length parameters in target allocation.
