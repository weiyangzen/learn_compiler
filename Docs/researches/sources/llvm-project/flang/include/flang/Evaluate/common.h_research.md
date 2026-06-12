# Research: sources/llvm-project/flang/include/flang/Evaluate/common.h

## Purpose
This header defines shared foundations for Flang's expression evaluation layer: comparison enums and helpers, real-flag propagation, host integer sizing, common class boilerplate macros, and `FoldingContext`. It is the common state and utility surface used by constant folding, shape analysis, intrinsic handling, and value arithmetic.

## Important APIs/data structures
Key enums are `Ordering` for totally ordered values and `Relation` for real comparisons that can be unordered. `Compare`, `Reverse`, `RelationFromOrdering`, and `Satisfies` encode Fortran comparison behavior, including blank-padded character comparison and unordered real relation handling.

`ValueWithRealFlags<A>` couples a computed value with accumulated IEEE/real diagnostic flags. `HostUnsignedInt<BITS>` selects the smallest native unsigned integer type that can store a requested bit width.

The class boilerplate macros standardize deleted default constructors, copy/move semantics, and variant-backed union constructors across the Evaluate AST.

`FoldingContext` owns diagnostic context and references default kinds, intrinsic procedure tables, target characteristics, language feature controls, temporary names, PDT analysis state, implied-DO indices, module-file status, and FP max/min behavior.

## Control flow
Most helpers are constexpr decision trees. `FoldingContext` is passed through folding and inquiry routines; callers temporarily change context state with `Restorer` objects such as `WithPDTInstance`, `WithoutPDTInstance`, `AnalyzingPDTComponentKindSelector`, and `SetRealFlagWarningContext`.

## Dependencies
The header depends on common support utilities, parser character/message types, Fortran feature controls, target rounding, default kinds, and forward declarations of semantic derived type specs plus target/intrinsic tables.

## Integration points
Every folding API in this group uses `FoldingContext`. Numeric headers consume `ValueWithRealFlags`, `Ordering`, and `Relation`; expression headers consume the boilerplate macros and forward-declared `Expr`.

## Risks
`FoldingContext` stores references, so lifetime must be managed by its creator. Context mutation is scoped but easy to misuse if restorer values are discarded too early. `HostUnsignedInt` only covers up to 64-bit native containers.

## Test/build signals
Build coverage should catch missing endian macros, template instantiation errors, and context constructor mismatches. Runtime tests should exercise character comparison padding, unordered relation handling, implied-DO lookup, and real-flag warning emission.
