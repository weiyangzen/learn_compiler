# Research: sources/llvm-project/clang/lib/CodeGen/CGBlocks.cpp

Source group: `group-004872-8726e0d98dcd`
Grouped report: `Docs/researches/groups/group-004872-8726e0d98dcd_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGBlocks.cpp`

**Purpose.** Implements Clang IR generation for block literals, block calls, and `__block` byref storage. The file turns AST capture metadata into concrete LLVM struct layouts, helper functions, runtime calls, and ABI-compliant globals/stack objects for ObjC/C++/ARC/OpenCL block semantics.

**Important symbols and configuration.**
- `computeBlockInfo`, `initializeForBlockHeader`, `addBlockLayout`, `getCaptureFieldType`: derive block literal layout, header fields, capture ordering, padding, and field types.
- `EmitBlockLiteral`, `GenerateBlockFunction`, `EmitBlockCallExpr`, `GetAddrOfBlockDecl`: main emission path for creating a block object, its invoke function, call site lowering, and capture access inside the invoke body.
- `buildBlockDescriptor`, `buildGlobalBlock`, `getBlockDescriptorName`, `getBlockCaptureStr`, `getCopyDestroyHelperFuncName`: emit ABI metadata and canonicalized symbol names so descriptors/helpers can be reused or COMDAT-folded.
- `computeCopyInfoForBlockCapture`, `computeDestroyInfoForBlockCapture`, `pushCaptureCleanup`: map capture types to helper/runtime behavior.
- `GenerateCopyHelperFunction`, `GenerateDestroyHelperFunction`: emit escaping-block copy/dispose routines.
- `getBlockByrefInfo`, `emitByrefStructureInit`, `buildByrefHelpers`, `emitBlockByrefAddress`: emit `__block` forwarding structures and per-type byref helpers.
- Runtime hooks: `_Block_object_assign`, `_Block_object_dispose`, `_NSConcreteGlobalBlock`, `_NSConcreteStackBlock`.
- Feature switches are pervasive: `LangOpts.OpenCL`, ObjC GC vs NonGC, ARC, exceptions, pointer authentication schemas, `DisableBlockSignatureString`, Windows/COFF, `StaticClosure`, debug info, and optimization level.

**Dependencies.**
- Depends heavily on `CodeGenFunction`, `CodeGenModule`, `CGCXXABI`, `CGObjCRuntime`, `CGOpenCLRuntime`, `ConstantEmitter`, and LLVM IR/data-layout APIs.
- Uses AST traits (`BlockDecl`, `BlockExpr`, `VarDecl`, `QualType`, ObjC encoding queries, destruction/copy classification) to decide emitted ABI shape and helper behavior.

**Integration role.**
- This is the core bridge between Clang semantic capture rules and the Blocks runtime ABI.
- It coordinates multiple subsystems: type lowering, runtime symbol declaration, pointer-auth signing, EH cleanup generation, debug info emission, PGO instrumentation, and OpenCL-specific block lowering.
- `CodeGenModule::GetAddrOfGlobalBlock` and `CodeGenFunction::EmitBlockLiteral` form the main external entry points.

**Risks.**
- Highly ABI-sensitive: struct field order, padding, flags, linkage, and descriptor strings must match runtime expectations exactly.
- Many cross-product behavior branches: ARC/non-ARC, ObjC GC, OpenCL, C++ records, non-trivial C structs, pointer auth, Windows DLL rules. Small changes can break only niche targets.
- Layout code assumes packed headers and carefully computes alignment gaps; regressions here would be silent miscompiles.
- Helper naming/content dedup relies on stable capture ordering and string encoding; changes affect ODR folding and binary compatibility.

**Study notes.**
- Start with `computeBlockInfo` to understand physical layout decisions, then `EmitBlockLiteral`/`GenerateBlockFunction` for codegen flow.
- Read copy/dispose classification (`computeCopyInfoForBlockCapture` / `computeDestroyInfoForBlockCapture`) before helper generation.
- Treat `__block` support as a separate ABI layer: forwarding pointer, flags/layout metadata, helper synthesis, runtime assign/dispose.
