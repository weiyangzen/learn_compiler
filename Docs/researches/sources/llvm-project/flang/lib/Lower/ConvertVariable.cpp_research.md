# Research: sources/llvm-project/flang/lib/Lower/ConvertVariable.cpp

## Purpose

`ConvertVariable.cpp` is the main lowering implementation for Fortran variables into FIR/HLFIR storage, declarations, and symbol-map entries. It decides whether each `pft::Variable` becomes a `fir.global`, stack allocation, CUDA allocation, common-block member, equivalence alias, mutable descriptor, boxed dummy, procedure pointer, or existing call-interface value. It also emits static and runtime initialization, finalization, allocatable deallocation, coarray allocation, array repacking, and `hlfir.declare` metadata.

The file is not limited to simple variable allocation. It is the integration point where semantic symbol properties, PFT variable classification, FIR builder APIs, HLFIR declaration conventions, CUDA/OpenACC/OpenMP attributes, common blocks, EQUIVALENCE, Cray pointers, and call interface lowering are made consistent.

## Important APIs and Data Structures

- `Fortran::lower::instantiateVariable(...)`: top-level dispatcher for a `pft::Variable`, selecting aggregate store, common block, alias, global, or local lowering.
- `Fortran::lower::defineModuleVariable(...)`: defines module-scope globals and aggregate stores.
- `Fortran::lower::defineGlobal(...)` and `declareGlobal(...)`: create `fir::GlobalOp` declarations/definitions and initializer regions.
- `Fortran::lower::mapSymbolAttributes(...)`: lowers type parameters, bounds, dummy/result mappings, descriptors, character lengths, and finally binds the symbol through `genDeclareSymbol`.
- `Fortran::lower::genDeclareSymbol(...)`: creates `hlfir::DeclareOp` for variables when appropriate and updates `SymMap`; also supports legacy symbol-map entries for procedures/common block names.
- `Fortran::lower::defineCommonBlocks(...)` and `genCommonBlockMember(...)`: create common-block globals and member addresses.
- `Fortran::lower::genPackArray(...)` and `genUnpackArray(...)`: implement dummy array repacking via `fir::PackArrayOp` and `fir::UnpackArrayOp`.
- `Fortran::lower::defaultInitializeAtRuntime(...)`, `initializeCloneAtRuntime(...)`, and local cleanup helpers: coordinate runtime initialization, destruction, and deallocation.
- `Fortran::lower::translateSymbolAttributes(...)`: converts semantic attributes into `fir::FortranVariableFlagsAttr`.

Key data structures include `Fortran::lower::pft::Variable`, `SymMap`, `AggregateStoreMap`, `BoxAnalyzer`, `fir::ExtendedValue`, `fir::MutableBoxValue`, `fir::BoxValue`, `fir::GlobalOp`, `hlfir::DeclareOp`, and CUDA `cuf::DataAttributeAttr`.

## Control Flow

Global lowering begins with name mangling and linkage selection. `instantiateGlobal` calls `declareGlobal` for module/submodule variables and `defineGlobal` for owning definitions. `defineGlobal` tries dense global initialization for simple initialized arrays, then handles allocatable/pointer descriptors, explicit initializers, derived-type default initialization, procedure pointers, and zero/undef fallback initialization. `createGlobalInitialization` creates the initializer region and emits `fir::HasValueOp`.

Local lowering goes through `instantiateLocal`. It first maps symbol attributes, then applies entry-time semantics: deallocate allocatable `INTENT(OUT)` dummies, finalize `INTENT(OUT)` dummies as required, perform default initialization, register CUDA frees, register finalization/deallocation cleanups, and register repack cleanup for eligible assumed-shape dummies.

`mapSymbolAttributes` is the most complex path. It handles procedures first, then allocatables/pointers uniformly by building or reusing a box allocation and creating a `MutableBoxValue`. Dummy descriptors may remain boxed when noncontiguous, assumed-rank, optional, or polymorphic. Other objects have character length, bounds, extents, and storage computed from dummy arguments, explicit specifications, or new local allocation. The final binding is emitted through `genDeclareSymbol`.

EQUIVALENCE lowering allocates or declares an aggregate byte store, records it in `AggregateStoreMap`, and maps each alias through byte offsets. Common block lowering first declares all common block globals, then finalizes delayed initializers so pointer initial data targets can refer to already-created common globals.

Call-interface helper paths map symbols needed for result and dummy specification expressions. They copy host-associated bindings when needed, map current dummy arguments from `CallerInterface`, and instantiate module/common dependencies.

## Dependencies

This file depends heavily on Flang lowering interfaces (`AbstractConverter`, `PFTBuilder`, `SymbolMap`, `CallInterface`, expression conversion, procedure designators), FIR/HLFIR builders and dialect ops, semantic queries from `flang/Semantics/tools.h`, runtime derived-type initialization/destruction builders, CUDA lowering helpers, OpenACC attributes, MIF/coarray support, and MLIR/FIR type utilities.

Expression dependencies include `convertExprToHLFIR`, `convertExprToAddress`, `convertExprToBox`, and initializer expression lowering. Runtime dependencies include derived type initialize/destroy routines and allocatable deallocation support. Target-specific dependencies include CUDA allocation/free ops and OpenACC declare attributes.

## Integration Points

- Lowering pipeline: this file binds semantic symbols to FIR/HLFIR values used by expression, statement, call, OpenMP/OpenACC, and runtime lowering.
- Module and global code generation: `defineModuleVariable`, `createIntrinsicModuleGlobal`, and `createRuntimeTypeInfoGlobal` create externally visible or linkonce data.
- Host association: `genDeclareSymbol` marks captured variables with `internal_assoc`, and call-interface mapping cooperates with host-associated symbols.
- Runtime semantics: default initialization, finalization, allocatable cleanup, and clone initialization are emitted through runtime builder calls.
- Descriptor semantics: allocatables, pointers, assumed-rank, optional, polymorphic, character, and array dummies are mapped to the correct `ExtendedValue`/box representation.
- Common/EQUIVALENCE: common block globals and aggregate byte stores integrate old Fortran storage association with normal symbol lookup.
- Accelerator support: CUDA data attributes select allocation kind and allocator index; OpenACC declare metadata is attached to globals; repack safety attributes account for OpenACC/OpenMP.

## Risks

- `mapSymbolAttributes` has many semantic branches; regressions can appear only for specific combinations such as optional character scalar boxes, unused ENTRY dummies, assumed rank, polymorphic dummies, Cray pointees, CUDA allocatables, or non-one lower bounds.
- Global initializer lowering deliberately uses isolated symbol maps; accidentally using current-region values in initializer regions can create invalid MLIR.
- Derived types with length parameters, some coarray cases, and several CUDA/descriptor combinations still route to `TODO`, so new language coverage must avoid silently falling through.
- EQUIVALENCE and COMMON storage depend on byte offsets and global declaration ordering; incorrect offsets or initializer tuple layout can break ABI-like behavior.
- Cleanup registration must match allocation strategy. Missing cleanup leaks temporaries or allocatables; extra cleanup can deallocate caller-owned dummy storage.
- Array repacking depends on finding the `fir.pack_array` through `hlfir.declare`; changes to declaration shape or symbol-map representation could break unpack.
- Attribute translation using ultimate symbols has a FIXME around volatile/asynchronous propagation for some module-variable cases.

## Test and Build Signals

Strong signals are Flang lowering tests that inspect FIR/HLFIR for globals, module variables, local derived-type initialization, allocatable/pointer descriptors, optional and assumed-rank dummies, character length handling, common blocks, EQUIVALENCE, Cray pointers, CUDA data attributes, OpenACC declare attributes, and array repacking. Runtime tests should cover finalization, allocatable component cleanup, `INTENT(OUT)` deallocation, and default initialization.

Build signals include successful compilation of this file with FIR/HLFIR dialect headers and no new `TODO` path reached for existing tests. IR checks should verify `fir.global`, `fir.has_value`, `hlfir.declare`, `fir.pack_array`, `fir.unpack_array`, descriptor operations, and runtime calls appear with the expected attributes and insertion points.
