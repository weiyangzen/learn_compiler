# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/FIROpPatterns.cpp

## Purpose

`FIROpPatterns.cpp` implements shared helper methods for `fir::ConvertFIRToLLVMPattern`, the base used by FIR-to-LLVM conversion patterns. It centralizes FIR type conversion conveniences, descriptor field extraction, descriptor-size computation, integer casting, allocation insertion placement, and target address-space lookup so the large conversion patterns in `CodeGen.cpp` do not duplicate descriptor and data-layout logic.

## Important APIs and Data Structures

- Constructor: `ConvertFIRToLLVMPattern::ConvertFIRToLLVMPattern(...)` stores pass options and initializes the MLIR LLVM conversion pattern base.
- Type helpers: `convertObjectType()`, `getBoxTypePair()`, `getBoxEleTy()`, and `getLlvmObjectTypeFromBoxType()`.
- Constant/cast helpers: `genI32Constant()`, `genConstantOffset()`, and `integerCast()`.
- Descriptor field readers: `getValueFromBox()`, `getDimsFromBox()` overloads, `loadDimFieldFromBox()`, `getDimFieldFromBox()`, `getStrideFromBox()`, `getBaseAddrFromBox()`, `getElementSizeFromBox()`, `getRankFromBox()`, `getExtraFromBox()`, `loadTypeDescAddress()`, and `genBoxAttributeCheck()`.
- Descriptor size helper: `computeBoxSize()` handles both fixed-rank and assumed-rank descriptor sizes.
- Allocation helpers: `getBlockForAllocaInsert()`, `genAllocaAndAddrCastWithType()`, `getAllocaAddressSpace()`, `getProgramAddressSpace()`, and `getGlobalAddressSpace()`.
- Local file helpers: `getLlvmPtrType()` and `getTypeDescFieldId()`.

## Control Flow

Most descriptor readers branch on whether a lowered box is represented as a pointer to descriptor storage or as an LLVM aggregate value. Pointer-backed descriptors use LLVM GEP plus load, attach TBAA metadata, and cast integer-sized fields if necessary. Aggregate descriptors use `llvm.extractvalue` with the descriptor field indices.

Dimension readers have two modes. Runtime dimension queries require a pointer-backed descriptor and call `loadDimFieldFromBox()` with a dynamic dimension index. Static dimension queries call `getDimFieldFromBox()` and can either load through a GEP or extract from an aggregate. Attribute checks load the descriptor attribute word, mask it, and compare the result with zero.

`computeBoxSize()` returns the converted descriptor type size for fixed-rank boxes. For assumed-rank boxes it computes scalar descriptor size plus `rank * sizeof(dim-field)` after reading rank at runtime, with an assertion that the one-rank descriptor layout equals scalar descriptor layout plus one dimension entry.

Alloca insertion uses `getBlockForAllocaInsert()` to find the correct block in outlined OpenMP operations, OpenACC recipe regions, or LLVM functions. `genAllocaAndAddrCastWithType()` inserts a one-element LLVM alloca at that block start in the data-layout alloca address space, then casts it to the program address space if the target requires distinct allocation and program spaces.

## Dependencies

The file depends on `FIROpPatterns.h`, `FIRBuilder.h`, OpenMP dialect interfaces, LLVM dialect ops and types, and LLVM debug support. The helper methods also rely on FIR descriptor constants, FIR type utilities, the Flang `LLVMTypeConverter`, MLIR `DataLayout`, OpenACC recipe interfaces, and TBAA attachment methods declared on the conversion-pattern base.

## Integration Points

`CodeGen.cpp` uses these helpers throughout most conversion patterns, especially box inquiry operations, descriptor construction, `fir.box` load/store, address arithmetic, and alloca generation. `CodeGenOpenMP.cpp` has a smaller parallel helper for object type conversion, while the deeper descriptor operations use the same FIR type converter and runtime descriptor layout assumptions. The address-space helpers integrate conversion with module-level MLIR data-layout memory spaces.

## Risks

Descriptor field indices and expected element types are ABI-critical. A mismatch in `kAddrPosInBox`, `kDimsPosInBox`, `kOptTypePtrPosInBox`, or rank-dependent descriptor layout would produce wrong loads or corrupted descriptors. Runtime dimension lookup asserts that the descriptor is in memory, so callers must not pass aggregate descriptor values for dynamic dimension inquiries. Integer casting uses sign extension by default; callers must ensure this matches descriptor field semantics. Alloca placement must preserve dominance and outline-region requirements for OpenMP/OpenACC. Address-space casts must match the target data layout or generated IR may be invalid for GPU/private-memory targets.

## Test and Build Signals

Build signals include successful compilation of all FIR conversion patterns that include `FIROpPatterns.h`. Test signals should cover descriptor field extraction from both aggregate and pointer-backed boxes, runtime and static dimension inquiries, rank/element-size/type-descriptor reads, pointer/allocatable attribute checks, assumed-rank descriptor-size computation, alloca insertion inside functions and outlined OpenMP/OpenACC regions, and nonzero target alloca/program/global address spaces. TBAA-enabled tests should confirm loads and memcpy operations receive the expected metadata.
