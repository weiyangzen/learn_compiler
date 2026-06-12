# Research: sources/llvm-project/flang/lib/Optimizer/Builder/HLFIRTools.cpp

## Purpose
`HLFIRTools.cpp` implements utility routines for manipulating HLFIR entities, variables, expressions, shape/bounds metadata, element access, type/character conversions, loop nests, temporaries, and assignment lowering support. It converts between HLFIR-level entities and FIR `ExtendedValue`/descriptor forms while preserving Fortran semantics such as lower bounds, character lengths, optional arguments, polymorphism, and contiguity.

## Important APIs and Data Structures
- Shape and bounds helpers include `getExplicitExtentsFromShape`, `genShape`, `getIndexExtents`, `genExtent`, `genLBound`, `genBounds`, `genLowerbounds`, `genRank`, and `genExtentsVector`.
- Entity base and declaration helpers include `Entity::getFirBase`, `Entity::mayHaveNonDefaultLowerBounds`, `Entity::mayBeOptional`, `genDeclare`, `genAssociateExpr`, `genVariableRawAddress`, `genVariableBoxChar`, `genVariableBox`, and `genVariableFirBaseShapeAndParams`.
- Dereference/load helpers include `derefPointersAndAllocatables`, `loadTrivialScalar`, `getElementAt`, `loadElementAt`, and `getVariableElementType`/`getEntityElementType`.
- Character/type-parameter helpers include `genLengthParameters`, `genCharLength`, `getCharLengthIfConst`, `convertCharacterKind`, and `genTypeAndKindConvert`.
- Elemental and loop helpers include `genElementalOp`, both `inlineElementalOp` overloads, `cloneToElementalOp`, `elementalOpMustProduceTemp`, `genLoopNest`, and `genLoopNestWithReductions`.
- Conversion helpers include `translateToExtendedValue`, `convertToValue`, `convertToBox`, and `convertToAddress`.
- Assignment/temp helpers include `genNoAliasArrayAssignment`, `genNoAliasAssignment`, `createTempFromMold`, `createStackTempFromMold`, `computeEvaluateOpInNewTemp`, and `computeEvaluateOpIn`.
- Section/contiguity helpers include `gen1DSection`, `designatePreservesContinuity`, `isSimplyContiguous`, and `isInsideHlfirWhereMaskedExpression`.
- Key types include `hlfir::Entity`, `EntityWithAttributes`, `hlfir::ExprType`, `hlfir::DeclareOp`, `hlfir::AssociateOp`, `hlfir::DesignateOp`, `hlfir::ElementalOp`, `hlfir::EvaluateInMemoryOp`, `fir::ExtendedValue`, `fir::BoxValue`, and FIR shape/box types.

## Control Flow
- Shape inquiry first tries explicit `fir.shape`, `fir.shape_shift`, or `hlfir.shape_of` producers. For expression shapes, unknown extents are recovered with `hlfir.get_extent`; unsupported shape reads are TODO.
- Lower-bound inquiry checks shape/shift producers, then dereferences mutable boxes and emits descriptor dimension reads when lower bounds are not explicit.
- `genDeclare` translates a `fir::ExtendedValue` into an `hlfir.declare`, deriving shape and length/type parameters from character boxes, array boxes, boxed values, and mutable boxes.
- `genAssociateExpr` associates an HLFIR expression with temporary variable-like storage, creating shape and type parameter operands and inserting scalar type conversions when expression storage type must differ from the lowered scalar value type.
- Raw address and box helpers dereference mutable boxes, unbox `fir.boxchar`, extract `fir.box` addresses, optionally rebox with forced box attributes, and preserve non-default lower bounds.
- `getElementAt` returns scalars unchanged, applies `hlfir.apply` for expression arrays, or emits `hlfir.designate` for variables. When non-default lower bounds are possible, one-based indices are shifted to the entity's lower-bound coordinate system.
- Length-parameter generation avoids creating temporaries for expression inquiries when possible by reading parameters from defining HLFIR ops such as concat, set_length, elemental, evaluate_in_memory, and apply. Character variables use explicit params, constant type lengths, mutable box loads, or `CharacterExprHelper`.
- Loop nest generation builds column-major loop nests from reversed extents. It can emit OpenMP workshare loop wrappers for unordered loops, disable vectorization through LLVM loop annotations, or thread reduction iter-args through nested `fir.do_loop` operations.
- `translateVariableToExtendedValue` is the core conversion path. It chooses original FIR bases when possible, keeps assumed-rank and non-contiguous/polymorphic/parameterized entities boxed, conditionally evaluates optional scalar boxes under `fir.is_present`, and otherwise builds scalar, character, array, or char-array extended values with extents and lower bounds.
- Expression-to-extended-value conversion may create an `hlfir.associate` with by-reference adaptation and returns a cleanup callback that emits `hlfir.end_associate`.
- No-alias assignment dereferences pointer/allocatable operands, computes extents from LHS and possibly RHS, emits an unordered loop nest for arrays, gets matching elements, then either invokes a scalar combine callback or emits `hlfir.assign`.
- Type/kind conversion handles scalar trivial conversions directly. Character kind conversion routes through the FIR character helper. Array conversions build an elemental expression and return cleanup that destroys the temporary expression; when requested, it can associate the result to preserve source lower bounds.
- Evaluate-in-memory support allocates a new temp when needed, maps the operation's inner memory to provided storage, and clones the region body into the current insertion point.
- Contiguity checks walk HLFIR/FIR definition chains through declare, convert, embox, rebox, and designate restrictions to determine whether an entity can be treated as simply contiguous.

## Dependencies
- Local headers: `HLFIRTools.h`, `Character.h`, `FIRBuilder.h`, `MutableBox.h`, runtime allocatable helpers, and `Todo.h`.
- FIR/HLFIR dialect types and ops: `fir::ShapeOp`, `ShapeShiftOp`, `ShiftOp`, `BoxDimsOp`, `ReboxOp`, `EmboxOp`, `BoxAddrOp`, `LoadOp`, `FortranVariableOpInterface`, `hlfir::DeclareOp`, `AssociateOp`, `DesignateOp`, `ElementalOp`, `ApplyOp`, `AsExprOp`, `NoReassocOp`, `EvaluateInMemoryOp`, `DestroyOp`, and `WhereOp`.
- MLIR support: IR mapping/cloning, type switching, OpenMP loop dialect, LLVM loop annotation attributes, and optional values.
- Uses `FirOpBuilder` extensively for constants, conversions, temporary allocation, shape creation, descriptor creation, and operation insertion.

## Integration Points
- Acts as the main adapter between HLFIR operations/entities and lower-level FIR builder factories.
- Calls `CharacterExprHelper` for character length inquiries, boxchar unboxing, and kind conversion.
- Uses `FirOpBuilder` shape, box, temporary, and conversion helpers when producing FIR-compatible values.
- Array assignment and elemental-expression lowering depend on these utilities to produce correct loop nests and cleanup behavior.
- OpenMP workshare lowering is integrated through `genLoopNest` when unordered loops permit workshare emission.

## Risks
- Several inquiries are TODO for shape reads, expression bounds, PDT length parameters, polymorphic stack temps, and some runtime character length cases.
- Optional scalar handling uses conditional evaluation and returns absent/zero results on the false path; consumers must honor the resulting `ExtendedValue` shape and cleanup.
- Lower-bound preservation is subtle. Incorrectly using raw one-based indices instead of shifted indices can misaddress arrays with non-default lower bounds.
- Expression association returns cleanup callbacks; missing cleanup can leave dangling HLFIR associate/destroy semantics, while premature cleanup can invalidate values.
- Array conversions and no-alias assignments assume the caller has handled aliasing or selected this path safely.
- Contiguity detection is conservative and definition-chain based; unsupported ops default to false, which may reduce optimization, while overly broad continuity assumptions would be correctness bugs.

## Test and Build Signals
- HLFIR lowering tests should cover variable-to-extended-value conversion, optional arguments, pointer/allocatable dereference, character length inquiries, non-default lower bounds, polymorphic boxes, elemental expression inlining, and no-alias array assignment.
- IR checks should verify expected `hlfir.declare`, `hlfir.associate/end_associate`, `hlfir.designate`, `hlfir.apply`, `hlfir.elemental`, `fir.box_dims`, `fir.embox/rebox`, `fir.do_loop`, OpenMP workshare loops, and cleanup `hlfir.destroy` operations.
- Regression signals include unexpected TODO hits, incorrect lower-bound or extent values, missing cleanup callbacks, wrong character kind/length propagation, and loss of contiguity information.
- Broad Flang HLFIR/FIR test suites are required because this file is a shared utility layer rather than an isolated feature implementation.
