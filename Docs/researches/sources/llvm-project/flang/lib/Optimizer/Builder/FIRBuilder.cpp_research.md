# Research: sources/llvm-project/flang/lib/Optimizer/Builder/FIRBuilder.cpp

## Purpose
`FIRBuilder.cpp` implements a broad set of construction utilities for Flang FIR lowering. It creates functions, runtime declarations, constants, local/global storage, temporaries, shapes, slices, boxes, semantic conversions, assignments, string literals, extent/bounds inquiries, C pointer field access, lifetime markers, and descriptor transformations. The file is a central bridge between Fortran lowering semantics and concrete FIR/MLIR operations.

## Important APIs and Data Structures
- Function/global creation: `createFunction`, `createRuntimeFunction`, `getNamedFunction`, `getNamedGlobal`, `createGlobal`, `createTypeInfoOp`, and `setInternalLinkage`.
- Type and constant helpers: `getRefType`, `getVarLenSeqTy`, `getRealType`, `createNullConstant`, `createIntegerConstant`, `createAllOnesInteger`, `createRealConstant`, `createStringLitOp`, `createZeroValue`, and `createOneValue`.
- Allocation helpers: `allocateLocal`, `getAllocaBlock`, `createTemporaryAlloc`, `createTemporary`, `createHeapTemporary`, `createAndDeclareTemp`, `genTempDeclareOp`, `genStackSave`, and `genStackRestore`.
- Conversion helpers: `convertWithSemantics`, `createVolatileCast`, `createConvertWithVolatileCast`, `fir::factory::createConvert`, `createStoreWithConvert`, and `loadIfRef`.
- Shape/slice/box helpers: `genShape`, `genShift`, `createShape`, `createSlice`, `createBox`, `createBoxValue`, and `getDescriptorWithNewBaseAddress`.
- Inquiry helpers: `readCharLen`, `readExtent`, `readLowerBound`, `readExtents`, `getExtents`, `readBoxValue`, `getNonDefaultLowerBounds`, `getNonDeferredLenParams`, and `getTypeParams`.
- Assignment helpers: `genScalarAssignment`, `genRecordAssignment`, component-by-component assignment internals, and record memcopy eligibility checks.
- Miscellaneous factory APIs: `uniqueCGIdent`, `locationToFilename`, `locationToLineNo`, `createStringLiteral`, `createExtents`, `componentToExtendedValue`, `arrayElementToExtendedValue`, `arraySectionElementToExtendedValue`, `genLenOfCharacter`, `getExtentFromTriplet`, `computeExtent`, `genMaxWithZero`, `deduceOptimalExtents`, `updateRuntimeExtentsForEmptyArrays`, `genDimInfoFromBox`, `genLifetimeStart`, and `genLifetimeEnd`.
- Important data structures include `fir::ExtendedValue`, `CharBoxValue`, `CharArrayBoxValue`, `ArrayBoxValue`, `BoxValue`, `MutableBoxValue`, `PolymorphicValue`, `fir::RecordType`, `fir::SequenceType`, `fir::BaseBoxType`, `fir::GlobalOp`, and MLIR symbol/data layout objects.

## Control Flow
- Function/global lookup first consults an optional symbol table and then the module. Global creation inserts at the module body end, restores the previous insertion point, and updates the symbol table when present.
- Local allocation elides shape extents and length parameters already represented statically in the type. `getAllocaBlock` routes stack allocations to special regions for OpenACC, OpenMP, CUF kernels, `fir.do_concurrent`, localities, reductions, or the function entry block.
- Temporary creation hoists static-shape/static-length stack temporaries to the alloca block, while dynamic temporaries remain at the current insertion point. CUDA data attributes switch allocation from `fir.alloca` to `cuf.alloc`.
- `convertWithSemantics` handles Fortran-specific conversions before falling back to `fir.convert`: scalar-to-complex inserts a zero imaginary part, complex-to-scalar drops the imaginary part, `fir.boxchar` is unboxed or built as needed, boxes can be unboxed to raw refs, procedure refs can be boxed as `fir.boxproc`, and selected legacy polymorphic cases rebox.
- Shape and slice helpers construct `fir.shape`, `fir.shape_shift`, `fir.shift`, and `fir.slice` from `ExtendedValue` lower bounds/extents. Full-array slicing converts extents and lower bounds into triplets.
- Box creation builds `fir.embox` or loads mutable boxes, preserving character length parameters, array shape, polymorphic source boxes, volatility, and assumed/unlimited polymorphic type choices.
- Inquiry functions prefer explicit metadata already held in `ExtendedValue`; otherwise they emit descriptor operations such as `fir.box_dims`, `fir.box_addr`, or `fir.box_elesize`.
- `readBoxValue` opens a descriptor into a more precise `ExtendedValue`, returning character boxes, array boxes, polymorphic values, or raw addresses depending on rank and element type.
- Scalar assignment dispatches by type. Characters use `CharacterExprHelper::createAssign`; records use `genRecordAssignment`; trivial types load if necessary, convert to the LHS element type, and store.
- Record assignment chooses runtime assignment when finalization may be needed, operands are boxed/polymorphic, components require deep copy or user assignment, or aliasing is unsafe. Otherwise it assigns component by component, including nested loops for static array components.
- String literal creation builds stable global names, hashing long literals and hex-encoding shorter ones, then emits a constant `fir.global` initialized with `fir.string_lit`.
- Extent helpers compute saturated extents from bounds/triplets, optimize constants, and normalize multidimensional empty arrays by setting all runtime extents to zero when any dimension is zero.

## Dependencies
- Builder and factory headers: `FIRBuilder.h`, `BoxValue.h`, `Character.h`, `Complex.h`, `MutableBox.h`, `Todo.h`.
- Runtime builder headers: allocatable allocation, assignment, and derived-type runtime calls.
- FIR/CUF dialects and support: FIR attributes/types/ops support, CUF ops, data layout, fatal errors, internal names, and utility functions.
- MLIR dialects: LLVM IR, OpenACC, OpenMP, arithmetic interfaces, symbol tables, locations, data layout, and operation builders.
- LLVM support: command-line option for long string literal naming, MD5 hashing, string extras, array refs, and error handling.
- Alias analysis is used to decide record assignment fast paths.

## Integration Points
- This file is the primary utility layer used by lowering code to create FIR operations consistently.
- `Character.cpp` and `Complex.cpp` helpers are called from semantic conversion, assignment, and zero/one constant generation paths.
- Runtime integration occurs through `fir::runtime::genAllocatableAllocate`, `genAssign`, `genAssignTemporary`, and derived assignment/finalization decisions.
- OpenMP/OpenACC/CUF region interfaces affect allocation placement and generated operation kinds.
- HLFIR tools consume many of these APIs for shapes, boxes, temporaries, assignment, and conversion to/from `ExtendedValue`.

## Risks
- Many unsupported cases intentionally call `TODO` or `emitFatalError`, including signed integer constants, derived type length parameter extraction, assumed-rank descriptor base replacement, dynamic component parameters, and some character length paths.
- Allocation placement is context-sensitive; incorrect region detection can place allocas in invalid regions or miss required pinning for outlined OpenMP code.
- `convertWithSemantics` is permissive for legacy reboxing and character length placeholders; misuse can produce semantically weak IR, especially for `fir.boxchar` lengths.
- Record assignment conservatively falls back to runtime in several cases; wrong alias, finalization, or component-copy decisions could cause incorrect deep-copy/finalization behavior.
- Global string literal symbol generation depends on a command-line threshold and stable MD5/hex naming; changing this can affect symbol names and tests.
- Descriptor reconstruction must preserve lower bounds, type parameters, volatility, polymorphic molds, and shape; missing any part can break assumed-shape, polymorphic, or character cases.

## Test and Build Signals
- Relevant tests include Flang FIR/HLFIR lowering, runtime-call generation, derived assignment/finalization, character and complex conversion, OpenMP/OpenACC/CUF allocation placement, and descriptor/shape inquiries.
- FileCheck-style IR tests should verify emitted `fir.alloca`, `fir.allocmem`, `fir.embox`, `fir.rebox`, `fir.box_dims`, `fir.slice`, runtime assignment calls, `llvm.lifetime.start/end`, and string literal globals.
- Regression signals include new `TODO` hits, assertion failures in descriptor/record/character handling, changed literal symbol names, missing fast-math/integer-overflow attributes, and incorrect loop/shape extents for empty arrays.
- A broad `check-flang` build/test run is the appropriate validation signal because this file underpins many lowering paths.
