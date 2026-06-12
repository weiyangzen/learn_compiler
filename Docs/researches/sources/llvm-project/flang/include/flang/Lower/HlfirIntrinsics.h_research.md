# Research: sources/llvm-project/flang/include/flang/Lower/HlfirIntrinsics.h

## Purpose
`HlfirIntrinsics.h` declares support for lowering transformational intrinsics to HLFIR intrinsic operations and defines the prepared-argument representation used before applying an intrinsic-specific interface.

## Important APIs/Data Structures
- `PreparedActualArgument` stores either an `hlfir::Entity` or `hlfir::ElementalAddrOp`, plus optional dynamic-presence state for optional actuals.
- `PreparedActualArguments` is a vector of optional prepared arguments, with `std::nullopt` representing syntactically absent actuals.
- `lowerHlfirIntrinsic` lowers a named intrinsic using prepared actuals, optional FIR argument lowering rules, and the statement result type.

## Control Flow
Prepared arguments can be normalized before calls by dereferencing pointers/allocatables, loading trivial scalars, associating array expressions into memory, or binding elemental indices. Accessors branch on whether the argument is a normal HLFIR entity or a vector-subscript elemental address. Dynamic optional state is queried separately and can be reset when an intrinsic consumes that aspect.

## Dependencies
The header depends on HLFIR builder/tools and ops, FIR builder/intrinsic rules, MLIR types/values/ranges, LLVM small vectors, and standard optional/string/variant support.

## Integration Points
Intrinsic lowering code uses this abstraction after generic expression lowering but before intrinsic-specific operation creation. It integrates with vector-subscript lowering through `hlfir::ElementalAddrOp`, with optional dummy handling through `isPresent`, and with HLFIR expression materialization through `hlfir::genAssociateExpr`.

## Risks
Incorrectly treating vector-subscripted arguments as ordinary entities can lose elemental indexing semantics. Array-expression association is needed for impure elemental calls; skipping it risks repeated evaluation or wrong side effects. Polymorphic vector subscripts are marked TODO and remain a known unsupported area.

## Test/Build Signals
Tests should cover HLFIR intrinsic lowering with optional arguments, vector subscripts, character lengths, polymorphic molds, array expression actuals, and impure elemental calls. Build errors are likely when HLFIR entity or builder APIs change because many methods are inline.
