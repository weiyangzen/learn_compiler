# Research: sources/llvm-project/flang/lib/Lower/ConvertExpr.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ff48fbc0d6fe_0001: lines 1-5785
- chunk_25ee9ac6e1e6_0002: lines 5786-7755

## Synthesized Findings

### chunk_ff48fbc0d6fe_0001 lines 1-5785

# Chunk Research: chunk_ff48fbc0d6fe_0001

Source path: `sources/llvm-project/flang/lib/Lower/ConvertExpr.cpp`  
Line range: 1-5785

## Scope Note

This chunk covers the top of Flang's expression lowering implementation through the beginning of `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)`. The range ends mid-function at line 5785, so later array-reference completion, public wrapper functions, and final class state definitions are cross-chunk dependencies rather than fully visible here.

## Purpose and Major APIs

The file implements lowering from `Fortran::evaluate::Expr` and related semantic nodes to FIR/MLIR values. This chunk defines the main scalar-expression lowering engine and the first large part of the array-expression lowering engine.

Visible command-line controls:

- `generateArrayCoordinate`: switches scalar array element lowering from `fir.coordinate_of` to `fir.array_coor`.
- `clInitialBufferSize`: declared for array constructor buffering, but use is outside this chunk.
- `optimizeTranspose`: enables inline `TRANSPOSE` lowering when converter options also allow it.
- `inlineCopyInOutForBoxes`: chooses inline copy loops versus runtime assignment helpers for descriptor-based copy-in/copy-out.

Visible top-level helpers include:

- Relational predicate translators: `translateSignedRelational`, `translateUnsignedRelational`, and `translateFloatRelational`.
- Optional argument helpers: `genActualIsPresentTest`, `genOptionalValue`, `genOptionalAddr`, `genOptionalBox`, and `absentBoxToUnallocatedBox`.
- Extended-value helpers: `arrayLoadExtValue`, `placeScalarValueInMemory`, `createInMemoryScalarCopy`, `genLoad`, `createBoxProcCharTuple`, and transpose-detection helpers.
- Array update helpers: `genScalarUserDefinedAssignmentCall`, `arrayModifyToExv`, `createDerivedArrayAmend`, `createCharArrayAmend`, and `convertToArrayBoxValue`.

The main visible classes are:

- `ScalarExprLowering`: lowers scalar expressions, scalar designators, procedure references, structure constructors, scalar loads, scalar arithmetic, scalar intrinsics, and call arguments.
- `ArrayExprLowering`: lowers array assignments, masked assignments, allocatable array assignment, lazy array temporaries, elemental assignments/subroutines/procedure calls, array expression loops, masks, slices, vector subscripts, and elemental scalar operations.

## Scalar Lowering Control Flow

`ScalarExprLowering` is a visitor-style class around `gen`, `genval`, and `genref` overloads. `gen` generally returns an address-like `fir::ExtendedValue`, `genval` returns a value-like result, and `genref` ensures a scalar non-reference expression can be materialized into temporary memory when an address is needed.

Scalar designator flow:

- Symbol references are retrieved from `AbstractConverter::getSymbolExtendedValue`.
- Mutable boxes are read when normal value/address semantics do not need mutable box identity.
- Function result symbols may be converted to their actual result storage type for multiple-entry functions.
- Cray pointees are lowered through `Fortran::lower::addCrayPointerInst`.
- Components are linearized by `reverseComponents`, field-indexed with `fir::FieldIndexOp`, then converted to an `ExtendedValue` with FIR factory helpers.
- Array elements use either `fir.coordinate_of` or `fir.array_coor` depending on `generateArrayCoordinate`.
- Coarray references delegate to `CoarrayExprHelper`.

Scalar value flow:

- Arithmetic, negation, power, complex construction, relational comparisons, logical operations, character concatenation, and MIN/MAX-style extrema map to MLIR arithmetic, FIR complex helpers, runtime character comparison, or FIR helper calls.
- Character scalar values carry length through `CharBoxValue`; substring lowering uses `CharacterExprHelper::createSubstring`.
- Parentheses insert `fir.no_reassoc`.
- Constants delegate to `Fortran::lower::convertConstant`, with initializer handling for derived constants.
- Structure constructors allocate a temporary record, initialize it through runtime derived-type initialization, and assign each constructor component with scalar assignment, array assignment, pointer association, or TODO/error paths for unsupported component kinds.

Procedure call flow:

- Intrinsics and intrinsic module procedures dispatch through `genIntrinsicRef`, using `fir::getIntrinsicArgumentLowering`, `prepareCustomIntrinsicArgument`, and `lowerCustomIntrinsic` when optional handling is custom.
- Statement functions are handled by pushing a symbol-map scope, binding dummy arguments to actual expressions, binding needed host-associated symbols, lowering the statement expression, then popping the scope.
- Non-elemental calls use `CallerInterface` and `genRawProcedureRef`.
- Actual arguments are lowered according to `PassEntityBy`: value, base address, box char, mutable box, box, address-and-length, char-procedure tuple, and value-attribute variants.
- `prepareActualToBaseAddressLike`, `genCopyIn`, and `genCopyOut` implement copies for VALUE arguments, non-contiguous arrays, optional arguments that may be absent, and descriptor-based runtime copy-in/copy-out.
- Pointers and allocatables modified by calls are tracked and synchronized back with `syncMutableBoxFromIRBox`.

## Array Lowering Control Flow

`ArrayExprLowering` uses continuations (`CC`) that accept an `IterationSpace` and produce an `ExtendedValue` for one element or one array update. It drives FIR array SSA operations such as `fir.array_load`, `fir.array_fetch`, `fir.array_update`, `fir.array_modify`, `fir.array_amend`, and `fir.array_merge_store`.

Public/static entry points visible in this chunk include:

- `lowerArrayAssignment`: sets projected copy-in/copy-out semantics for the LHS, computes destination shape, lowers the RHS as ref-transparent, then either finalizes an explicit iteration space or emits `fir.array_merge_store`.
- `lowerAnyMaskedArrayAssignment`: dispatches scalar FORALL assignment versus array assignment when explicit and/or implicit mask spaces are active.
- `lowerArrayOfPointerAssignment`: records pointer-assignment bounds and lowers scalar pointer assignment in explicit iteration spaces; ranked RHS auto-boxing is TODO.
- `lowerAllocatableArrayAssignment`: lowers RHS first to get shape, reallocates the mutable box with `genReallocIfNeeded`, then lowers assignment into each possible new LHS storage branch.
- `lowerBoxedArrayExpression`: requires the resulting array expression to lower to a box-like value.
- `lowerNewArrayExpression`: creates a temporary array expression result, merges the computed value into the temp, and returns an `ArrayBoxValue`/`CharArrayBoxValue`.
- `lowerLazyArrayExpression`: creates ragged/lazy array storage and stores each element through a custom destination continuation.
- `lowerElementalUserAssignment`, `lowerElementalSubroutine`, and `lowerScalarUserAssignment`: lower elemental user assignment/subroutine semantics in explicit iteration contexts.

Loop construction:

- `genIterationShape` chooses shape from precomputed destination shape, destination `array_load`, array operands, or an elemental passed object.
- `genIterSpace` allocates a destination temp if needed, runs an optional prelude, creates implicit loops with `genImplicitLoops`, and nests WHERE mask conditionals inside the innermost loop.
- `genImplicitLoops` builds `fir.do_loop` nests from extent values, using `extent - 1` closed upper bounds and preserving an array SSA inner argument when updating an array.
- `lowerArrayExpression(CC, Type)` runs the element continuation, stores or amends the destination with `ccStoreToDest` or `defaultStoreToDestination`, finalizes element-local cleanup, emits `fir.result`, and returns the outer array result as an abstract array extended value.

Mask handling:

- `genMasks` evaluates WHERE mask expressions before assignment side effects.
- For explicit spaces with lazily allocated masks, `prepareRaggedArrays` walks the explicit loop stack, allocates header/data levels via runtime ragged-array helpers, and rebinds mask closures.
- `genMaskAccess` returns a continuation that maps iteration indices through `originateIndices`, reads a mask element with `fir.array_coor`, and converts it to `i1`.

Elemental call handling:

- `genElementalArgument` adjusts constituent semantics for by-reference, data-address, and by-value elemental arguments, materializing non-variable elements in memory when required.
- `genElementalIntrinsicProcRef` pre-lowers elemental intrinsic arguments into continuations and delegates each element call to intrinsic lowering. Custom optional intrinsic handling carries both element continuations and presence tests.
- `genElementalUserDefinedProcRef` builds a `CallerInterface`, creates one continuation per actual argument, handles pass-by modes, enforces ordered loops for impure or modifying elemental procedures, and emits one call per element.
- `genTransposeProcRef` optimizes `TRANSPOSE` by swapping 2D destination/iteration shape and indexing the argument with reversed iteration values.
- `genProcRef` chooses inline transpose, elemental intrinsic/user-defined calls, scalar transformational calls inside explicit spaces, or hoisted non-elemental calls whose result is then indexed as an array.

Array expression operators:

- Scalar/typeless expressions can be forwarded as invariant continuations.
- Elementwise conversions, complex parts, parentheses, integer/real/complex negation, binary arithmetic, division, power, extrema, complex construction, character concatenation, length-setting, and constants are implemented as continuations over `IterationSpace`.
- Vector subscript support starts here: conversions around vector subscripts are ignored for fetching, vector subscript symbols can be extracted, vector extents can update `destShape`, and vector elements are fetched with a one-dimensional projected iteration space.
- Slice index construction starts in `genSliceIndices`, building triplets, destination shape entries, and projection continuations for triplets, vector subscripts, and scalar subscripts.

## State and Invariants

`ConstituentSemantics` is central. It distinguishes scalar value/address/box modes and array modes such as `RefTransparent`, `ByValueArg`, `CopyInCopyOut`, `ProjectedCopyInCopyOut`, `CustomCopyInCopyOut`, and `RefOpaque`. `PushSemantics` temporarily changes this mode with RAII.

Important visible `ArrayExprLowering` state includes:

- `semant`: current constituent-lowering semantics.
- `explicitSpace` and `implicitSpace`: FORALL and WHERE contexts.
- `ccStoreToDest`, `ccLoadDest`, and `ccPrelude`: optional continuations overriding destination creation, element storage, and pre-loop allocation.
- `destination`: active `fir::ArrayLoadOp` representing the array SSA destination.
- `destShape`: explicit or inferred iteration extents.
- `arrayOperands`: array bases/shapes/slices collected while lowering operands.
- `elementCtx`: whether element-local temporary cleanup scope is active.
- `loweredProcRef`: procedure-ref context used for shape inference.
- Pointer assignment state is partially visible through `setPointerAssignmentBounds`, `lbounds`, `ubounds`, and `isPointerAssignment` references; the backing members and some helpers are defined later.

Key invariants and assumptions:

- Scalar compare lowering expects unboxed scalar operands; arrays are expected to be handled by array lowering.
- `arrayLoadExtValue` rejects sliced `fir.array_load` and has TODO paths for components requiring dereference/type-parameter recovery.
- Many assignment paths require destination shape to be known before loop construction.
- Derived and character array elements are treated as memory references; trivial numeric/logical elements are assigned by value.
- Elemental user procedures that may modify arguments or are impure force ordered loops.
- Optional descriptor reads must be guarded or converted to safe unallocated boxes before unconditional inquiry.
- Parenthesized variables passed as arguments may require copies to avoid argument association with original storage.

## Dependencies

This chunk depends heavily on Flang lowering and FIR infrastructure:

- Lowering APIs: `AbstractConverter`, `SymMap`, `StatementContext`, `CallerInterface`, `CallInterface`, procedure-designator conversion, variable conversion, mutable-box association/reallocation/deallocation, intrinsic call lowering, custom intrinsic handling, multi-image/coarray helpers, mangling/type conversion, and array assignment wrappers.
- FIR builder/factory APIs: `FirOpBuilder`, `ExtendedValue`, box/array/character/complex factories, `genScalarAssignment`, `genRecordAssignment`, shape/lower-bound/extent readers, `createBox`, `readBoxValue`, mutable-box reads/sync, temp creation, and helper conversions.
- FIR dialect ops: `ArrayLoadOp`, `ArrayMergeStoreOp`, `ArrayUpdateOp`, `ArrayAmendOp`, `ArrayModifyOp`, `ArrayAccessOp`, `ArrayCoorOp`, `CoordinateOp`, `FieldIndexOp`, `EmboxOp`, `EmboxCharOp`, `EmboxProcOp`, `ReboxOp`, `ShiftOp`, `ShapeOp`, `ShapeShiftOp`, `SliceOp`, `DoLoopOp`, `IfOp`, `ResultOp`, `LoadOp`, `StoreOp`, `AllocMemOp`, `FreeMemOp`, `AbsentOp`, `IsPresentOp`, `NoReassocOp`, `UndefOp`, and arithmetic ops.
- Runtime builders: character compare/copy, derived initialize/destroy, assignment runtime (`AssignTemporary`, `CopyOutAssign`), contiguity checks, inquiry helpers, and ragged-array allocation.
- Front-end/evaluate APIs: expression variants, procedure refs, constants, designators, array refs, components, substrings, descriptor inquiries, statement-function metadata, actual arguments, type categories, ranks, symbol collection, whole-symbol/component extraction, contiguity checks, vector-subscript checks, and constant extents.

## Risks and TODOs Visible in This Chunk

Correctness risks and incomplete paths:

- Floating comparison signaling/quiet behavior is acknowledged as incomplete for IEEE NaN cases.
- `arrayLoadExtValue` has a TODO for pointer/allocatable/component paths requiring dereference and type-parameter generation.
- BOZ scalar lowering is TODO.
- Structure constructors do not support component length parameters, polymorphic components, allocatable component deep copy, or procedure pointer component assignment in this path.
- Descriptor rank and stride inquiry, type-parameter inquiry, and assumed-rank details are TODO.
- Character array concatenation and several dynamic character length cases are TODO.
- PDT/derived type length parameters are repeatedly unsupported for temps, optional scalar copies, allocatable assignment RHS length gathering, array temps, and contiguous optional arguments.
- Polymorphic array temps and several polymorphic argument cases are TODO or intentionally lose dynamic type information.
- Copy-in/copy-out has complex runtime-conditional behavior; descriptor copies use runtime assignment helpers by default and inline loops only with the option set.
- Optional allocatable/pointer and optional polymorphic box handling relies on precise presence tests and box type conversions; mistakes here can produce invalid descriptor reads or wrong absence semantics.
- Elemental procedure lowering rejects dynamically optional elemental arguments in several cases.
- Parentheses around array arguments in elemental calls is TODO and explicitly notes skipped copy-in/copy-out analysis.
- Mask lowering with ragged arrays depends on explicit loop stack shape and careful insertion-point restoration.
- Vector subscripts note undefined behavior for repeated updates and cannot be used while creating fir.box values.
- Slice projection has FIXME notes around lower bounds for components.
- The chunk ends while constructing boxed substring/slice behavior, leaving the rest of array-reference lowering unresolved in this report.

## Unresolved Cross-Chunk References

The following symbols or behavior are referenced in this chunk but not fully visible before line 5785:

- Completion of `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)`, which should finish slice construction, array-load creation, and element fetch/update behavior.
- Definitions later in `ArrayExprLowering` for `genOptionalArrayFetch`, `genarrForwardOptionalArgumentToCall`, `nextPathSemantics`, `isBoxValue`, `isLeftHandSide`, `setLoweredProcRef`, `setPointerAssignmentBounds`, `setUnordered`, `isUnordered`, and the actual data members for pointer bounds/state.
- Later lowering of `DataRef`, `ComponentPath`, nested component paths, substring-on-array references, parent component updates, and pointer-assignment array references.
- Public `Fortran::lower::createSome...` wrapper functions near the end of the file, which expose `ScalarExprLowering` and `ArrayExprLowering` to the rest of lowering.
- Array constructor lowering and buffer-size option use are not covered by this chunk.



### chunk_25ee9ac6e1e6_0002 lines 5786-7755

# Chunk Research: chunk_25ee9ac6e1e6_0002

Source: `sources/llvm-project/flang/lib/Lower/ConvertExpr.cpp`
Line range: 5786-7755

## Scope

This chunk covers the end of `ArrayExprLowering` and the public lowering entry points that follow it. It starts in the middle of the `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)` base array-reference routine, continues through optional elemental argument handling, array constructor lowering, logical/relational array expression lowering, explicit-iteration-space data-reference path lowering, `ArrayExprLowering` state accessors, and then exits the anonymous namespace into `Fortran::lower::*` wrappers for scalar expressions, array assignments, boxing, subroutine calls, explicit iteration-space array loads/stores, and Cray pointer address conversion.

The chunk is not standalone: earlier lines define `ArrayExprLowering`, `ComponentPath`, `IterationSpace`, `ConstituentSemantics`, `genMasks`, `lowerArrayExpression`, assignment drivers, scalar lowering helpers, character/derived array amend helpers, vector-subscript helpers, and the first half of `genarr(const ExtValue &, ComponentPath &, mlir::Value)`.

## APIs and Entry Points

In-chunk methods on `ArrayExprLowering` include:

- `genarr(const ExtValue &, ComponentPath &, mlir::Value CrayPtr = nullptr)`: lowers an array storage value plus component/slice path into a continuation `CC` producing element values, element addresses, boxed arrays, or update continuations depending on `semant`.
- `genOptionalArrayFetch(const SomeExpr &)`: prepares an optional array actual for elemental procedure/intrinsic calls, returning an element-fetch continuation, an `isPresent` test, and the element type.
- `genarrForwardOptionalArgumentToCall(const SomeExpr &)`: handles scalar or array optional actuals for elemental calls by producing a continuation that yields the actual element or a zero value when absent.
- `reduceRank(mlir::Type, mlir::Value)`: computes a boxed sequence type after invariant dimensions in a `fir.slice` reduce rank.
- `genarr` overloads for `ComplexPart`, `Substring`, `FunctionRef`, `ArrayConstructor`, logical operators, relational operators, `Designator`, `Symbol`, `Component`, `ArrayRef`, `CoarrayRef`, `NamedEntity`, and `DataRef`.
- Array constructor helpers: `computeElementSize`, `memcpyType`, `createCallMemcpy`, `growBuffer`, `copyNextArrayCtorSection`, and `genArrayCtorInitializer` overloads.
- Explicit-iteration data-reference helpers: `ranked`, `extendComponent`, `lowerPath`, `genSubstringBounds`, `applyPathToArrayLoad`, `genImplicitArrayAccess`, `genAsScalar`, and pointer-assignment tail checks.
- State/semantic accessors: constructors, `getLoc`, `isCopyInCopyOut`, `isProjectedCopyInCopyOut`, `isCustomCopyInCopyOut`, `isLeftHandSide`, `isBoxValue`, `isReferentiallyOpaque`, `isValueAttribute`, `nextPathSemantics`, `isUnordered`, `setUnordered`, pointer-assignment bounds helpers, and `setLoweredProcRef`.

Public or namespace-scope APIs after the class include:

- `createSomeExtendedExpression`, `createSomeInitializerExpression`, `createSomeExtendedAddress`, and `createInitializerAddress`.
- Three overloads of `createSomeArrayAssignment`.
- `createAnyMaskedArrayAssignment`, `createAllocatableArrayAssignment`, and `createArrayOfPointerAssignment`.
- `createSomeArrayTempValue`, `createLazyArrayTempValue`, and `createSomeArrayBox`.
- `createMutableBox`.
- `isParentComponent`, `updateBoxForParentComponent`, and `createBoxValue`.
- `createSubroutineCall`.
- `genArrayLoad` template plus `ArrayRef` specialization.
- `createArrayLoads`, `createArrayMergeStores`, and `addCrayPointerInst`.

## Control Flow

The opening region completes array section lowering. It builds or reuses a `fir.slice`, adjusts substring bounds to zero-based offset plus nonnegative size, applies component path types through `fir::applyPathToType`, records the array operand/shape, and then branches by constituent semantics.

For `BoxValue`, it reduces rank through `reduceRank`, chooses `fir.box` or `fir.class` when applicable, adjusts character substring LEN to unknown length, preserves non-default lower bounds and nondeferred LEN params when there is no slice, and emits either `fir.rebox` or `fir.embox`. The returned continuation simply forwards a `fir::BoxValue`.

For `RefOpaque`, it returns a continuation that converts loop indices with `fir::factory::originateIndices`, emits `fir.array_coor`, and wraps character substrings using `genLenOfCharacter` and `CharacterExprHelper::createSubstring`. This path intentionally avoids copy-in/copy-out.

For ordinary array values, it creates `fir.array_load` from the base memref, or from the loaded Cray pointee address if `CrayPtr` is provided. From there:

- Projected copy-in/copy-out stores `destination = arrLoad` and returns either `ccStoreToDest` or `defaultStoreToDestination`.
- Custom copy-in/copy-out emits `fir.array_modify` inside the continuation and returns an abstract array extended value.
- Copy-in/copy-out returns the loaded array value.
- VALUE attribute fetches/accesses an element, stores it into an adapted temporary, and returns that temp as the element extended value.
- The default path emits `fir.array_access` for adjusted element types, with character substring handling, or `fir.array_fetch` for plain scalar elements.

Optional elemental argument lowering first evaluates inquiry/presence state outside the element loop. Optional boxed assumed-shape/polymorphic arrays may be transformed with `absentBoxToUnallocatedBox`; mutable boxes are read. The `fir.array_load` is marked with the optional attribute so later passes know its shape is unsafe to use unconditionally. Array optional operands are pushed as `mayBeAbsent` fallback shapes. The forward-to-call wrapper returns a scalar optional value directly for rank zero, and for arrays emits an element-level `fir.if` that yields either the fetched element or a zero value.

Array constructors are lowered to an incremental heap-buffer pattern. `genarr(ArrayConstructor)` allocates or defers a buffer, tracks current position and capacity in temporaries, visits each ac-value, lowers scalar elements or nested array values, computes element size, copies sections into the buffer, grows the buffer as needed, records character length from the first character element, attaches a cleanup `fir.freemem`, then returns a continuation over the constructed `ArrayBoxValue` or `CharArrayBoxValue`. `ImpliedDo` initializers emit a `fir.do_loop`, push an implied-do binding into `symMap`, thread the buffer through the loop-carried argument, finalize per-loop `StatementContext` scopes, and return a non-copy result for the loop-produced buffer.

Logical and relational array operations are elemental continuations. Boolean logical operations convert operands to `i1` and emit `arith` boolean/comparison ops. Numeric/complex/character relations delegate to signed/unsigned/floating predicate translators, `fir::CmpcOp`, or runtime character compare. Designators and data refs route through `ComponentPath` to either implicit access or explicit-space loaded-array access.

Explicit iteration-space data references use pre-existing `fir.array_load` bindings from `ExplicitIterSpace`. `lowerPath` walks the reversed path, building prefix/suffix component lists, slice indices, scalar subscript offsets, field indices, and optional coordinate-extension functions for boxed pointer/allocatable components. `applyPathToArrayLoad` lowers the final access/update behavior against the existing load and its loop-carried value: projected assignments use `fir.array_update` or `fir.array_amend`; custom assignments use `fir.array_modify`; transparent/opaque reads use `fir.array_access` or `fir.array_fetch`; pointer assignment may embox a regular RHS element into a pointer box.

After `ArrayExprLowering`, the public wrappers mostly dispatch into `ScalarExprLowering` or `ArrayExprLowering` static drivers. `createSubroutineCall` has the most control flow: user-defined assignment is split into elemental array assignment, scalar defined assignment inside FORALL, unsupported non-elemental FORALL array assignment, or ordinary scalar-expression lowering outside WHERE/FORALL. Non-assignment subroutine calls assert there is no active WHERE/FORALL context, route elemental calls with array args to `lowerElementalSubroutine`, otherwise lower as a normal expression and return the base value.

Explicit iteration-space support at the end emits `fir.array_load` operations before a loop nest with `createArrayLoads`, binds them into `ExplicitIterSpace`, and later emits `fir.array_merge_store` after the outer loop with `createArrayMergeStores`, then clears/reset loop state and advances the explicit-space counter.

## State and Data

Key mutable `ArrayExprLowering` fields visible here are:

- `ccStoreToDest`, `ccPrelude`, and `ccLoadDest`, which customize assignment lowering around generated continuations.
- `destination`, set to the active `fir.array_load` for merge/update cases.
- `destShape`, seeded from the first array operand or destination and adjusted by slices, vector subscripts, and transpose logic from earlier code.
- `arrayOperands`, appended for ordinary and optional array operands to induce implicit iteration space shape.
- `explicitSpace` and `implicitSpace`, normalized to non-null only when active/non-empty by the constructor.
- `semant` and one-shot `nextPathSemant`, which control whether arrays lower as values, references, boxes, VALUE temporaries, or update targets.
- `lbounds` and `ubounds`, which encode pointer-assignment bounds-spec/remap state and alter RHS/LHS boxed-pointer handling.
- `unordered`, which records whether generated loops may be unordered.
- `loweredProcRef`, used by earlier elemental context code to recover call iteration shape.

Array constructor state is stored in generated FIR temporaries, not C++ fields: `.buff.size`, `.buff.pos`, heap `mem`, optional `charLen`, and loop-carried buffer values in implied-do loops. Buffer growth doubles to `2 * needed`, updates `buffSize`, calls the FIR realloc helper, and returns the new memory through `fir.if`.

Path state is accumulated in `ComponentPath`: `reversePath`, `prefixComponents`, `suffixComponents`, `trips`, `substring`, `pc` iteration-space mapper, `extendCoorRef`, and `applied`. This chunk mutates those fields heavily and resets parts of them after path application.

## Dependencies

This chunk depends on Flang lowering infrastructure:

- FIR/HLFIR builder operations and types: `fir::FirOpBuilder`, `fir::ArrayLoadOp`, `ArrayFetchOp`, `ArrayAccessOp`, `ArrayUpdateOp`, `ArrayModifyOp`, `ArrayAmendOp`, `ArrayMergeStoreOp`, `SliceOp`, `EmboxOp`, `ReboxOp`, `BoxAddrOp`, `CoordinateOp`, `AllocaOp`, `AllocMemOp`, `FreeMemOp`, `IfOp`, `DoLoopOp`, `FieldIndexOp`, `LoadOp`, `StoreOp`, `AbsentOp`, and FIR box/sequence/character/record/pointer/class types.
- MLIR arithmetic/control support: `arith::SubIOp`, `AddIOp`, `MulIOp`, `CmpIOp`, `SelectOp`, `XOrIOp`, `AndIOp`, `OrIOp`, `CmpFOp`, `LLVM::MemcpyOp`, `func::FuncOp`, and function types.
- Fortran evaluate/semantics APIs: `SomeExpr`, `Expr`, `Designator`, `FunctionRef`, `ProcedureRef`, `ArrayConstructor`, `ImpliedDo`, `ArrayRef`, `Component`, `DataRef`, `NamedEntity`, `ComplexPart`, `Substring`, `Relational`, `LogicalOperation`, `IsVariable`, `HasVectorSubscript`, `IsAllocatableOrPointerObject`, `MayBePassedAsAbsentOptional`, `GetLastSymbol`, `IsPointer`, `IsPureProcedure`, and parent component flags.
- Lowering helpers defined earlier or elsewhere: `ScalarExprLowering`, `translateSomeExprToFIRType`, `lowerNewArrayExpression`, assignment lowering static methods, `asScalar`, `asScalarRef`, `asScalarArray`, `asInquired`, `genActualIsPresentTest`, `genOptionalValue`, `absentBoxToUnallocatedBox`, `arrayLoadExtValue`, `convertElementForUpdate`, `defaultStoreToDestination`, `populateBounds`, `getShape`, `isArray`, `isElementalProcWithArrayArgs`, intrinsic lowering utilities, caller interface utilities, and character/record assignment factories.
- Runtime/factory support: realloc discovery, memcpy argument creation, character compare/copy/substring helpers, lower-bound/extent readers, non-default lower-bound and nondeferred LEN extraction, record assignment, and zero-value creation.

## Risks and Edge Cases

- The chunk starts mid-function after substring lower-bound conversion; correctness of the first lines depends on earlier code ensuring `substringBounds` is nonempty and type-compatible.
- Several cases remain `TODO` or fatal: dynamic non-character sized constructor elements, PDT size/offset, deep copy for records with allocatable members, unhandled constructor extended values, type/descriptor inquiry in array expressions, structure constructors, coarray references, procedure designators, parenthesized arguments in elemental calls, nontrivial optional elemental user-defined procedures, non-elemental user-defined array assignment inside FORALL, array-as-element assignment, and pointer/allocatable component part-ref assignments in some FORALL contexts.
- `reduceRank` infers rank from slice triples and treats `undef` middle operands as invariant dimensions; incorrect slice encoding from earlier chunks would silently change boxed rank.
- Character substring handling is split across box, opaque reference, default access, and projected update paths. LEN/offset bugs are possible because some paths use unknown LEN boxes while others compute `genLenOfCharacter` from the load or sequence type.
- Optional array handling intentionally creates array loads whose shape may be undefined when absent; safety relies on the optional attribute and on consumers only using those shapes conditionally or as fallback.
- Array constructor copying uses raw `llvm.memcpy` for array sections and character values backed by address storage. This depends on correct element byte-size computation, volatility propagation, and the assumption that shallow copying is acceptable except for the explicitly rejected allocatable-member records.
- `genArrayCtorInitializer(ImpliedDo)` records the first character length in a temporary allocated inside the loop body scope, then loads it after the loop. That pattern assumes the temporary lifetime and initialization are valid for all non-empty character constructor cases.
- Explicit-space `lowerPath` has explicit FIXME/TODO notes for non-1 lower bounds on components and type parameter threading. Scalar component subscripts after the base often subtract constant one instead of a real component lower bound.
- `applyPathToArrayLoad` mutates captured `components` in lambdas, including `resetExtendCoorRef`; repeated invocation assumptions are subtle because continuations may be copied and evaluated in generated loop contexts.
- Pointer assignment paths depend on `lbounds` presence only; bounds-spec versus bounds-remap details are used elsewhere. The RHS emboxing path notes that type parameters from the load may not match the final subobject.
- `createBoxValue` avoids `createSomeArrayBox` when vector subscripts are present, falling back to extended address plus `createBox`; vector-subscript boxing semantics therefore depend on scalar/address lowering outside this chunk.
- `createSubroutineCall` asserts subroutine calls are not allowed inside active WHERE/FORALL unless user-defined assignment handling is selected; callers must enforce that routing before invoking this API.
- `addCrayPointerInst` constructs an embox/box_addr/conversion sequence based on pointer and pointee types; invalid or unexpected Cray pointer FIR types could produce bad pointer-to-pointer conversions.

## Unresolved Cross-Chunk References

- The beginning of `genarr(const ExtValue &, ComponentPath &, mlir::Value)` is outside this chunk, including setup for substring bounds, `ComponentPath::isSlice`, `builder.createSlice`, and the exact conditions that reach line 5786.
- The definitions of `ArrayExprLowering` type aliases, `CC`, `IterSpace`, `ArrayOperand`, `ComponentPath`, and many core methods such as `lowerArrayAssignment`, `lowerNewArrayExpression`, `lowerArrayExpression`, `genMasks`, and `defaultStoreToDestination` are outside this chunk.
- Scalar expression lowering (`ScalarExprLowering`) is defined before this chunk and is heavily reused by public wrappers and `genArrayLoad`.
- Helper functions for character/derived array amend and abstract array extended-value conversion are defined before this chunk.
- Intrinsic/procedure call lowering paths that feed `genarr(FunctionRef)` and `createSubroutineCall` rely on earlier code for `genProcRef`, elemental argument preparation, and caller interface behavior.
- The public declarations for the `Fortran::lower::*` functions are outside this source slice, likely in lowering headers consumed by bridge/statement lowering code.
- The final per-file behavior requires earlier chunks to explain how implicit loop nests are created, how `arrayOperands` and `destShape` are consumed, and how merge-store cleanup is coordinated around this tail code.

