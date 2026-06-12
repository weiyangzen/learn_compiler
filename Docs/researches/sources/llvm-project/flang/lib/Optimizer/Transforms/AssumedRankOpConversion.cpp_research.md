# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AssumedRankOpConversion.cpp

## Purpose
`AssumedRankOpConversion.cpp` lowers FIR assumed-rank helper operations to runtime calls and regular FIR constructs. It handles descriptor reboxing for assumed-rank values and tests for assumed-size descriptors.

## Important APIs/Data Structures
The pass is `AssumedRankOpConversion`, derived from `fir::impl::AssumedRankOpConversionBase`. Rewrite patterns are `ReboxAssumedRankConv` for `fir::ReboxAssumedRankOp` and `IsAssumedSizeConv` for `fir::IsAssumedSizeOp`. Helpers map FIR box types to CFI attributes and map `fir::LowerBoundModifierAttribute` to `Fortran::runtime::LowerBoundModifier`.

## Control Flow
The pass builds a module symbol table and kind mapping, inserts both rewrite patterns, disables greedy region simplification, and applies patterns greedily. `ReboxAssumedRankConv` creates a maximum-rank box type, computes optional derived-type descriptor data, creates attribute and lower-bound modifier constants, emits `fir::runtime::genCopyAndUpdateDescriptor`, loads and converts the temporary descriptor, and guards the runtime call with `fir.is_present` when the input is optional. `IsAssumedSizeConv` replaces the query with `fir::runtime::genIsAssumedSize`.

## Dependencies
The file depends on FIRBuilder, runtime support builders, FIR dialect/types/utilities, type-code support, Fortran max-rank constants, runtime support enums, func dialect, pass support, and greedy rewrite infrastructure.

## Integration Points
The conversion bridges FIR descriptor operations to Flang runtime descriptor APIs. It should run before lowering phases that cannot handle `fir.rebox_assumed_rank` or `fir.is_assumed_size` directly.

## Risks
`fir.rebox_assumed_rank` with `fir.ref<fir.box<...>>` input is a TODO and will stop compilation. Runtime descriptor copying is described as potentially expensive for assumed-rank. The file ends after the anonymous namespace and, in this snapshot, does not show a factory function tail, so registration is presumably generated or handled elsewhere; this should be checked if pass construction issues appear.

## Test/Build Signals
Tests should cover allocatable, pointer, and ordinary boxes; lower-bound modifier variants; optional absent and present paths; derived-type dtype changes; polymorphic/non-polymorphic transitions; assumed-size queries; and the TODO path for box-address input. Build signals include runtime descriptor support and generated pass definitions.
