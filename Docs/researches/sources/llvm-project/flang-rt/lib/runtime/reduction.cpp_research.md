# Research: sources/llvm-project/flang-rt/lib/runtime/reduction.cpp

## Purpose

`reduction.cpp` implements several non-SUM Fortran reduction intrinsics: integer bit reductions `IALL`, `IANY`, `IPARITY`, logical reductions `ALL`, `ANY`, `PARITY`, and `COUNT`. Other reductions such as `SUM`, `PRODUCT`, `DOT_PRODUCT`, and extrema are intentionally implemented in separate files.

## Important APIs/Data Structures

- `IntegerAndAccumulator`, `IntegerOrAccumulator`, and `IntegerXorAccumulator` accumulate integer bitwise AND, OR, and XOR using an intermediate type.
- `LogicalReduction` enumerates `All`, `Any`, and `Parity`.
- `LogicalAccumulator<REDUCTION>` accumulates logical truth values and supports early termination for `ALL` and `ANY`.
- `CountAccumulator` counts true logical elements and returns a 64-bit result for total reductions.
- `LogicalReduceHelper` and `CountDimension` are kind-dispatch functors for `DIM=` reductions.
- Public entry points include `IAll*`, `IAny*`, `IParity*`, `All`, `Any`, `Parity`, `Count`, and their `Dim` variants.

## Control Flow

Integer total reductions delegate to `GetTotalReduction` with an accumulator appropriate for the operation. Small integer kinds use a 32-bit intermediate, kind 8 uses a 64-bit intermediate, and kind 16 is conditional on 128-bit support.

Integer `DIM=` reductions validate that the descriptor category is integer or unsigned, then call `PartialIntegerReduction`, which dispatches by kind and traverses one source vector per result element.

Logical total reductions use `GetTotalLogicalReduction`, which checks that `DIM` is valid for the scalar-return ABI, iterates the rank-one descriptor, and stops early when the accumulator reports the result is known.

Logical and count `DIM=` reductions allocate a result with `CreatePartialReductionResult`, iterate every result element, expand result subscripts back into source subscripts, and reduce the removed dimension with `ReduceLogicalDimToScalar`.

## Dependencies

- `flang/Runtime/reduction.h` declares the public runtime APIs.
- `flang-rt/runtime/reduction-templates.h` provides shared integer and descriptor reduction infrastructure.
- `Descriptor`, `Dimension`, `SubscriptValue`, `TypeCode`, and `CppTypeFor` represent runtime descriptors and element kinds.
- `IsLogicalElementTrue`, `ApplyLogicalKind`, `ApplyIntegerKind`, and `CreatePartialReductionResult` are helper APIs from runtime tools/templates.
- `Terminator` and `RUNTIME_CHECK` enforce descriptor type and rank expectations.

## Integration Points

- Lowered intrinsic calls select kind-specific scalar entry points or generic descriptor-producing `Dim` entry points.
- `COUNT(DIM=, KIND=)` integrates with integer-kind dispatch so the caller controls result integer kind.
- Logical reductions integrate with descriptor logical truth conversion rather than assuming C++ `bool` storage for every LOGICAL kind.
- The file shares result allocation semantics with other partial reduction intrinsics via `CreatePartialReductionResult`.

## Risks

- `GetTotalLogicalReduction` accepts only `dim` values from 0 to 1 and assumes the scalar ABI is used for rank-one logical arrays; passing higher-rank descriptors to this path crashes.
- Integer reductions allow unsigned descriptors in integer paths; tests need to verify that the `allowUnsignedForInteger` template behavior remains intentional.
- `COUNT` total reductions always return `std::int64_t`, while `COUNT(DIM=)` uses caller-selected kind; lowering must choose the matching ABI.
- Early termination for `ALL` and `ANY` is correct for total and per-vector reductions, but any future side-effect-like instrumentation in logical element access would observe fewer visits.

## Test/Build Signals

- Tests should cover all logical kinds for `ALL`, `ANY`, `PARITY`, and `COUNT`, including zero-sized dimensions and non-default lower bounds.
- Integer bit reductions need signed and unsigned descriptors for kinds 1, 2, 4, 8, and conditionally 16.
- `COUNT(DIM=, KIND=)` should be tested for supported integer result kinds and invalid kind diagnostics.
- Build coverage for 128-bit integer entry points depends on `__SIZEOF_INT128__`.
