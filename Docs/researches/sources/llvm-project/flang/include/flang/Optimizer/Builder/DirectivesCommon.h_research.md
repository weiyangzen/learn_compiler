# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/DirectivesCommon.h

## Purpose
`DirectivesCommon.h` collects FIR/HLFIR helper utilities shared by directive lowering paths, especially OpenMP and OpenACC data operand handling. It turns Fortran entities into base addresses and directive bounds operands while preserving optional-argument behavior, descriptor metadata, character lengths, lower bounds, and assumed-size array conventions.

## Important APIs/Data Structures
`fir::factory::AddrAndBoundsInfo` packages the lowered address, raw input value, optional-present test, and optional box type. `getDataOperandBaseAddr` unwraps `hlfir.declare`, detects optional dummy arguments, and conditionally loads `fir.box` or `fir.boxchar` references. Template helpers `gatherBoundsOrBoundValues`, `genBoundsOpFromBoxChar`, `genBoundsOpsFromBox`, `genBaseBoundsOps`, and `genImplicitBoundsOps` create directive-specific bounds ops for generic `BoundsOp`/`BoundsType` pairs. `isOptionalArgument` checks `hlfir::DeclareOp` Fortran attributes for `optional`.

## Control Flow
The typical flow starts with a lowered symbol address, normalizes it through `getDataOperandBaseAddr`, then chooses bounds generation by raw type: descriptors use `fir.box_dims`, sequence types use ExtendedValue extents, and dynamic-length character or boxchar operands use character length extraction. Optional descriptors and boxchars emit `fir.if` regions so absent values produce safe zero/default bounds while present values load and query the descriptor.

## Dependencies
The header depends on `BoxValue.h`, `FIRBuilder.h`, `Todo.h`, HLFIR ops, FIR ops, MLIR arith, OpenACC, and OpenMP dialect definitions. It also relies on FIR helpers such as `unwrapRefType`, `BaseBoxType`, `BoxCharType`, `LoadOp`, `UnboxCharOp`, `BoxDimsOp`, and `factory::readExtent/readLowerBound`.

## Integration Points
OpenMP/OpenACC lowering can instantiate the templates with their own bounds operation types. The helpers bridge front-end HLFIR declarations and lower-level directive dialect operands, so later lowering expects the returned bounds values to encode lower bound, upper bound, extent, byte stride, and base lower bound consistently.

## Risks
The APIs are template-heavy and assume rank/type consistency between `ExtendedValue`, `AddrAndBoundsInfo`, and the MLIR value types. Optional handling is subtle: loading a descriptor too early would be invalid for absent optional arguments. Assumed-size and character bounds are special cases that can silently produce wrong directive data regions if rank or length metadata is stale.

## Test/Build Signals
Useful signals include compiling OpenMP/OpenACC tests that map arrays, optional arguments, assumed-size arrays, dynamic-length characters, and descriptor-backed entities. Build failures would likely surface as template instantiation errors against directive bounds ops; runtime or FileCheck failures would show incorrect `fir.if`, `fir.box_dims`, or bounds operands in lowered MLIR.
