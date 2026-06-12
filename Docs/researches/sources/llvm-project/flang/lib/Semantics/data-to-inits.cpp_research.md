# Research: sources/llvm-project/flang/lib/Semantics/data-to-inits.cpp

## Purpose
This file checks Fortran DATA statement object/value correspondence and converts accepted DATA initializations into static initializer expressions. It also combines explicit and default initialization for storage-associated objects and creates compiler temporaries when equivalenced static objects need one shared initialization image.

## Important APIs/data structures
The exported APIs are `AccumulateDataInitializations(...)` overloads, `ConstructInitializer(...)`, and `ConvertToInitializers(...)`.

`ValueListIterator` iterates DATA values while expanding repetition counts and detecting fatal negative repetitions. `DataInitializationCompiler` scans DATA objects, implied DO loops, designators, and whole symbols; folds designators into `evaluate::OffsetSymbol` elements; converts values to destination types; and writes bytes or pointers into `SymbolDataInitialization`. `SymbolDataInitialization` itself is declared in the header and stores an `evaluate::InitialImage` plus initialized byte ranges.

Other important helpers include `HasDefaultInitialization()`, `PopulateWithComponentDefaults()`, `CheckForOverlappingInitialization()`, `IncorporateExplicitInitialization()`, `ComputeMinElementBytes()`, `CombineEquivalencedInitialization()`, `MakeDefaultInitializationExplicit()`, and `ProcessScopes()`.

## Control flow
Accumulation begins with `AccumulateDataInitializations()`, which constructs a `DataInitializationCompiler` from a DATA value list and scans each DATA object. Scanning handles variables, designators, nested DATA implied DO loops, and whole-symbol legacy initialization. Designators are folded into one or more offset symbols; each element consumes one DATA value after successful initialization.

`InitElement()` performs the main validation. It checks for missing or surplus values, out-of-range designators, oversized objects, pointer and procedure-pointer initialization rules, null pointer misuse, array-valued DATA values, conversion to destination type, BOZ and Hollerith extensions, constant-ness, length mismatch, and duplicate byte-image additions. Accepted bytes are stored in an `InitialImage` and the affected byte range is recorded.

`ConvertToInitializers()` first constructs initializers for derived-type-owned symbols, then optionally processes global scopes for equivalenced storage associations before constructing non-derived-type initializers. `ProcessScopes()` walks relevant scope kinds, finds storage associations, calls `CombineEquivalencedInitialization()` for initialized associations, and optionally materializes default component initialization. Final construction writes initializer expressions back into `ObjectEntityDetails` or `ProcEntityDetails`.

## Dependencies
This implementation depends on `pointer-assignment.h`, evaluate folding/designator/initial-image APIs, expression analysis, semantic tools for pointer/procedure/type/storage properties, parser DATA statement structures, and scope storage association APIs. It relies on symbol sizes and offsets that are computed by the layout pass.

## Integration points
The file bridges semantic checking, constant folding, and later lowering by transforming DATA syntax into symbol initializer state. It interacts directly with pointer assignment validation, default component initialization, common/equivalence storage layout, compiler-created symbols, and semantic diagnostics.

## Risks
This code is sensitive to byte offsets, symbol sizes, and storage association ordering. DATA implied DO arithmetic can be tricky for negative steps and zero-step diagnostics. The maximum initialization size prevents memory blowups but produces a TODO diagnostic for huge objects. Two compile-time switches, `makeDefaultInitializationExplicit` and `removeOriginalInits`, preserve disabled behavior that could affect semantics if changed. The code mutates symbol initialization state, so ordering relative to offset computation and derived-type processing matters.

## Test/build signals
Tests should cover scalar and array DATA initialization, repetition counts, surplus and missing values, implied DO loops including zero step, out-of-range designators, pointer and procedure-pointer DATA initialization, null pointer cases, BOZ/Hollerith extensions, nonconstant values, wrong character lengths, duplicate identical and distinct initialization, equivalenced initialized objects, COMMON-associated objects, default component initialization interactions, and compiler-created combined initialization symbols. Build signals include successful compilation against evaluate initial-image and pointer-assignment APIs.
