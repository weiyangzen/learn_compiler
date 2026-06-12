# Research: sources/llvm-project/flang/lib/Lower/ConvertConstant.cpp

## Purpose

`ConvertConstant.cpp` lowers folded Fortran constants into FIR/MLIR values, extended values, string literals, aggregate literals, and readonly globals. It handles scalar integer, unsigned, logical, real, complex, character, and derived constants; dense global creation for intrinsic constant arrays; inlined aggregate construction for global initializers; and outlined constant storage for larger or reusable literals.

The file provides constant-lowering support used by expression, variable, and initializer lowering code. Its outputs are FIR values or `fir::ExtendedValue` wrappers that preserve array extents, lower bounds, and character lengths.

## Important APIs and Data Structures

- `Fortran::lower::tryCreatingDenseGlobal(...)`: public helper that attempts to create a `fir.global` initialized with an MLIR `DenseElementsAttr` for logical, integer, real, or complex array constants.
- `Fortran::lower::ConstantBuilder<T>::gen(...)`: template entry point instantiated for all specific evaluate types. It dispatches rank-zero constants to scalar lowering and rank-positive constants to array-literal lowering.
- `Fortran::lower::genInlinedStructureCtorLit(...)`: public helper that returns an inlined `fir.type` value for a derived-type structure constructor.
- `DenseGlobalBuilder`: local class that converts supported `evaluate::Constant` values into MLIR attributes, reverses FIR array shape into tensor shape, and creates dense-initialized globals when possible.
- `convertToAttribute<TC, KIND>(...)`: converts scalar evaluate values into MLIR attributes suitable for dense elements. It covers wide integers with `APInt`, canonical/noncanonical logicals, reals via `APFloat`, and complex values as two float attributes.
- `genScalarLit(...)`: overloaded template family for scalar constants. It emits integer/logical/real/complex constants, `fir.string_lit` for character constants, or inlined/outlined derived-type literal values.
- `genInlinedArrayLit(...)`: builds a `fir.array` value inside a `fir.global` body with `fir.insert_value` and `fir.insert_on_range`.
- `genOutlineArrayLit(...)`: creates or reuses a readonly global for an array constant and returns its address.
- `genArrayLit(...)`: wraps inlined or outlined array constants in `fir::ArrayBoxValue` or `fir::CharArrayBoxValue` with extents, lower bounds, and character length.
- `genStructureComponentInit(...)`: inserts a single component initializer into an in-progress derived-type value, including special handling for allocatable, pointer, procedure pointer, and builtin C pointer components.

## Control Flow

Dense global creation starts at `tryCreatingDenseGlobal`. `DenseGlobalBuilder::tryCreating` visits the initializer expression and only tries logical, integer, real, or complex expressions. If conversion succeeds and attributes are nonempty, `tryCreatingGlobal` builds a ranked tensor type from the reversed FIR sequence shape, constructs `DenseElementsAttr`, and calls `builder.createGlobal`.

Scalar constant lowering enters through `ConstantBuilder<T>::gen`. Rank-zero character constants create a `fir::CharBoxValue` around a string literal/address plus length. Rank-zero derived constants translate the derived type to a FIR record type and call derived scalar lowering. Numeric/logical scalar constants return direct FIR/MLIR values.

Real constants are parsed from hexadecimal dumps through `consAPFloat`, which also recognizes signed `inf` and `nan` spellings. Integer and unsigned constants use signless MLIR integer constants, with explicit `APInt` construction for 16-byte values. Logical constants use `i1` for canonical logicals and bitcast from an integer word for noncanonical logical values. Complex constants lower their real and imaginary parts, then use `fir::factory::Complex`.

Character lowering has two modes. In initializer contexts it emits a `fir.string_lit` directly. In expression contexts it outlines the literal into readonly storage. KIND=1 strings use `fir::factory::createStringLiteral`; wider character kinds build a unique global name from raw bytes, create a link-once global if missing, and return `fir.addr_of`.

Derived scalar lowering uses `genInlinedStructureCtorLitImpl` when inlining is requested. It starts from `fir.undef`, walks structure constructor component values, initializes parent/extension records as needed, and inserts each component through `genStructureComponentInit`. When outlining is requested, it creates or reuses an internal global constant named by `converter.getUniqueLitName`.

Array constants go through `genArrayLit`. It constructs the FIR sequence type from the evaluate constant shape and element type, then either inlines the array with `genInlinedArrayLit` or outlines it with `genOutlineArrayLit`. Inlined character and derived arrays insert each element individually. Inlined numeric/logical arrays compress runs of equal adjacent values with `fir.insert_on_range`. Outlined numeric/logical/real/complex arrays first try a dense attribute global, then fall back to a global body built by `genInlinedArrayLit`.

The private `genConstantValue` overloads validate that expressions really contain constants or derived structure constructors, then call `convertConstant` or `genInlinedStructureCtorLit`. These helpers are used recursively by derived component initialization.

## Dependencies

- Evaluate-layer types: `Fortran::evaluate::Constant`, `Scalar`, `StructureConstructor`, specific type categories, shape/subscript helpers, and expression visitors.
- Lowering infrastructure: `AbstractConverter`, type conversion, derived-type translation, variable conversion helpers for initial data targets, mangling/unique literal names, statement context, symbol maps, and builtin module C pointer field names.
- FIR builder and factory helpers: `FirOpBuilder`, complex construction, mutable box helpers, string literal/global helpers, unallocated/null box creation, and TODO/fatal diagnostics.
- MLIR/FIR operations and attributes: `arith.constant`, `fir.string_lit`, `fir.global`, `fir.has_value`, `fir.undef`, `fir.insert_value`, `fir.insert_on_range`, `fir.field_index`, `fir.addr_of`, `fir.convert`, `fir.bitcast`, `DenseElementsAttr`, `RankedTensorType`, integer/float/array/string attributes.
- CUDA/FIR global metadata can be passed through `cuf::DataAttributeAttr` when dense globals are created.

## Integration Points

- Expression lowering consumes `ConstantBuilder<T>::gen` and `convertConstant`-style behavior to materialize folded constants as FIR/HLFIR-compatible values.
- Global and initializer lowering use direct `fir.string_lit`, inlined array values, `fir.has_value`, and dense global initialization paths to build `fir.global` bodies efficiently.
- The unique literal name interface on `AbstractConverter` de-duplicates outlined derived and array constants.
- Derived-type initialization integrates with record field naming from the converter, builtin `iso_c_binding` C pointer layout, pointer/allocatable initial data target helpers, and expression-to-address conversion for procedure pointer component targets.
- Array extended values expose shape, lower bounds, and character length to downstream lowering via `fir::ArrayBoxValue` and `fir::CharArrayBoxValue`.

## Risks

- Dense globals support only intrinsic logical/integer/real/complex arrays. Character, derived, nested structure, and empty arrays fall back or fail to create dense attributes by design.
- FIR sequence shape is reversed for MLIR tensor dense attributes. A shape-ordering mistake would silently scramble array initialization.
- Noncanonical logical constants preserve raw storage bits; treating all logicals as booleans would lose required representation details.
- Real parsing currently has TODO coverage for quiet versus signaling NaNs, so NaN payload/signaling semantics may be incomplete.
- Wide integer and wide character handling rely on exact bit widths, byte reinterpretation, and target kind maps; these are sensitive to kind-size assumptions.
- Derived structure constructors have unsupported or partial paths for parameterized derived types and components with length parameters.
- Allocatable components in constant structure constructors are only accepted for NULL-like initialization; non-null allocatable component values trigger a fatal error.
- Very large array constants can still generate huge global initializer bodies when dense attributes are unavailable. The file explicitly notes memory/time concerns and has a TODO for arrays exceeding `SmallVector` practical limits.

## Test and Build Signals

- Scalar tests should cover integer and unsigned kinds including 16-byte values, canonical and noncanonical logicals, real kinds including half, bfloat, single, double fallback, x87 extended, quad, infinities, NaNs, and complex constants.
- Character tests should cover KIND=1 and wider character literals, initializer-context direct `fir.string_lit`, expression-context outlined readonly storage, and length propagation in `fir::CharBoxValue` and `fir::CharArrayBoxValue`.
- Array tests should check rank/shape/extents, non-one lower bounds, empty arrays, repeated numeric values using `fir.insert_on_range`, dense global creation, and fallback global-body initialization.
- Derived-type tests should cover empty records, inheritance/extension parent insertion, pointer and procedure pointer components, allocatable NULL initialization, builtin C_PTR/C_FUNPTR constants, and unsupported PDT/length-parameter diagnostics.
- Build signals include FIR/MLIR verifier acceptance of generated global initializers, stable unique global names for repeated literals, and Flang lowering tests that match `dense` attributes, `fir.string_lit`, `fir.insert_value`, `fir.insert_on_range`, and `fir.addr_of` patterns.
