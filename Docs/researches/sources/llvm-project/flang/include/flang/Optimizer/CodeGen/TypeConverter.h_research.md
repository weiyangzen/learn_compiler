# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/TypeConverter.h

## Purpose

`TypeConverter.h` declares `fir::LLVMTypeConverter`, the main FIR-to-LLVM dialect type conversion class used by Flang CodeGen.

## Important APIs and Data Structures

The file defines descriptor field position constants such as `kAddrPosInBox`, `kDimsPosInBox`, and dimension tuple positions. `LLVMTypeConverter` derives from `mlir::LLVMTypeConverter` and provides `offsetType`, `indexType`, `convertRecordType`, `requiresExtendedDesc`, `convertBoxType`, `convertBoxTypeAsStruct`, `convertBoxProcType`, `characterBitsize`, `convertCharType`, `convertPointerLike`, `convertSequenceType`, `convertTypeDescType`, `getKindMap`, `attachTBAATag`, and `getDataLayout`.

## Control Flow

Clients construct the converter from a module, TBAA controls, and data layout. Conversion patterns call the type conversion methods to map FIR records, boxes, box procs, characters, pointers, arrays, and type descriptors into LLVM dialect types.

## Dependencies

Dependencies include `Todo.h`, `TBAABuilder.h`, `Target.h`, FIR types, FIR context and kind mapping support, MLIR LLVM type conversion, and LLVM debug support.

## Integration Points

This type converter is used by `FIROpPatterns.h`, FIR-to-LLVM pass construction, target ABI lowering, descriptor modeling, and TBAA tag attachment.

## Risks

Descriptor position constants must align with descriptor model and runtime ABI. Unknown-rank boxes require conservative handling. Character kind mapping and target specifics affect binary compatibility. TBAA attachment must remain optional and correct.

## Test/Build Signals

Build signals include successful conversion-pattern compilation and target-specific implementation linkage. Test signals include type conversion checks for FIR records, arrays, boxes, boxproc, characters, descriptors, unknown rank, and TBAA-enabled memory operations.
