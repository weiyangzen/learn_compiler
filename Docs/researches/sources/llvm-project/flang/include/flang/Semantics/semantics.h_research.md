# Research: sources/llvm-project/flang/include/flang/Semantics/semantics.h

## Purpose
Defines the top-level semantic-analysis context and driver. `SemanticsContext` owns shared compiler state, diagnostics, scopes, folding context, module dependencies, common blocks, and parse trees; `Semantics` runs analysis for one parsed program.

## Important APIs/Data Structures
`SemanticsContext` exposes default kinds, language features/options, target characteristics, global/intrinsic scopes, messages, module dependency tracking, scope index, construct stack, builtin-module loading, common-block consolidation, symbol defined/used tracking, and program-tree persistence. `ConstructNode` and `ConstructStack` model active executable constructs. `Semantics` wraps `Perform`, diagnostics emission, symbol dumping, and hermetic module output mode.

## Control Flow
Clients construct `SemanticsContext`, configure paths/options, create `Semantics`, and call `Perform`. Semantic passes use the context to emit diagnostics, push/pop constructs, resolve scopes, check index-variable redefinition, load builtin modules, and save module parse trees.

## Dependencies
Depends on module-dependence tracking, program tree, scope, symbol, evaluate intrinsics/target/folding, parser messages, language feature controls, and language options.

## Integration Points
This is the hub between parser, semantic resolution/checking, evaluate folding, module files, lowering preparation, and diagnostics. Many helper headers accept or store `SemanticsContext &`.

## Risks
Because the context owns global mutable state, pass ordering and lifetime are critical. Diagnostics depend on `location_` being set for context-free `Say`. Scope indexing must match source ranges for `FindScope`.

## Test/Build Signals
Almost all Flang semantic tests exercise this header indirectly. Important signals include module loading, intrinsic/builtin module use, common-block conflict diagnostics, index-variable checks, warnings-as-errors, and successful `Semantics::Perform`.
