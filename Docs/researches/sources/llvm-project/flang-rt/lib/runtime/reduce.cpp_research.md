# Research: sources/llvm-project/flang-rt/lib/runtime/reduce.cpp

## Purpose

`reduce.cpp` implements the Fortran 2023 `REDUCE` intrinsic for scalar total reductions and `DIM=` partial reductions. It supplies runtime entry points for integer, unsigned, real, complex, logical, character, and derived-type arrays, and supports user operations passed either by reference or by value.

## Important APIs/Data Structures

- `ReduceAccumulator<T, isByValue>` holds the current scalar result, the user operation pointer, optional identity, and a `Terminator`.
- `BufferedReduceAccumulator<T, OP, hasLength>` handles reductions whose result is returned through caller-owned storage, notably complex, character, and derived types; it alternates two temporary buffers to avoid aliasing operation inputs and outputs.
- Entry points are `RTDEF(Reduce*Ref)`, `RTDEF(Reduce*Value)`, and `RTDEF(Reduce*Dim*)` for each supported type/kind family.
- Logical reductions reuse integer reduction entry points by casting logical operations to the corresponding integer-kind operation signatures.
- Character entry points use explicit element length parameters, while derived-type entry points use descriptor element byte size.

## Control Flow

Total reductions create a `Terminator`, instantiate an accumulator with the array, operation, identity, and source location, then call `GetTotalReduction` with the expected type category/kind and intrinsic name.

Partial reductions create the same accumulator and call `PartialReduction`, passing the result descriptor, source array, result element byte size, `DIM=`, optional mask, and terminator. The shared reduction template drives descriptor iteration and calls `AccumulateAt()` and `GetResult()` on the accumulator.

`ReduceAccumulator` initializes its result from the first visited element. Later elements are combined either as `operation(oldValue, operandValue)` for value operations or `operation(&oldValue, operandAddress)` for reference operations. If no element is visited, it returns `IDENTITY=` when present or crashes.

`BufferedReduceAccumulator` copies the first operand into a temporary buffer, then alternates source and destination temporary buffers for each operation call. For character operations, `hasLength` passes output, left length, left operand, right operand, and operand lengths to the user operation.

## Dependencies

- `flang/Runtime/reduce.h` defines public runtime signatures and operation pointer typedefs.
- `flang-rt/runtime/reduction-templates.h` supplies total and partial descriptor traversal.
- `Descriptor`, `SubscriptValue`, `TypeCategory`, and `CppTypeFor` model Fortran array and element types.
- `Terminator`, `RUNTIME_CHECK`, `OwningPtr`, `SizedNew`, and runtime `memcpy` provide diagnostics and allocation.
- Floating availability macros such as `HAS_FLOAT80`, `HAS_LDBL128`, and `HAS_FLOAT128` gate extended real/complex entry points.

## Integration Points

- Lowered Fortran `REDUCE` calls select a kind-specific `RTDEF` entry point based on element category, kind, by-reference/by-value operation ABI, and whether `DIM=` is present.
- The file relies on common reduction templates also used by `sum.cpp`, `reduction.cpp`, and other intrinsic implementations.
- User-provided reduction procedure pointers cross the frontend/runtime ABI boundary, so signatures in this file must match declarations in runtime headers and lowering.
- Character and derived-type reductions integrate with descriptor byte sizes rather than C++ scalar return types.

## Risks

- The `ordered` parameter is accepted by the entry points but not used here; ordering behavior depends on the serial traversal provided by the reduction templates.
- A reduction over an empty effective set without `IDENTITY=` terminates at runtime, which is correct but can surprise callers when a mask excludes all elements.
- The logical wrappers reinterpret operation function pointers through integer signatures; ABI drift between logical and integer kinds would be hazardous.
- `BufferedReduceAccumulator` allocates two element-sized temporary buffers per reduction accumulator; very large derived or character elements can make reductions allocation-heavy.
- User operations must tolerate the exact by-value/by-reference and character-length calling conventions; mismatched procedure interfaces can corrupt memory.

## Test/Build Signals

- Build coverage is kind-dependent: 128-bit, float80, and float128 entry points only compile when their feature macros are enabled.
- Runtime tests should cover total and `DIM=` reductions, masked empty reductions with and without `IDENTITY=`, character length propagation, derived-type element sizes, and both operation ABIs.
- Regression tests should compare logical reductions against the integer-wrapper path for all logical kinds.
- Allocation failure and invalid descriptor diagnostics surface through `Terminator` crashes from this file and shared reduction templates.
