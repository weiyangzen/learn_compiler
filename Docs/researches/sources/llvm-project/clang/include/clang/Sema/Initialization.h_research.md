# Research: sources/llvm-project/clang/include/clang/Sema/Initialization.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Initialization.h`
- Purpose: core semantic model for object/reference initialization, including entity classification, syntactic initialization form, and executable initialization sequences.
- Important symbols: `InitializedEntity` classifies what is being initialized (`Variable`, `Parameter`, `Base`, `LambdaCapture`, `Binding`, etc.) with a compact tagged union and factory constructors. `InitializationKind` models syntax/context (`Direct`, `Copy`, `Value`, list init, cast forms) plus source locations. `InitializationSequence` is the main semantic engine: it records steps (`SK_UserConversion`, `SK_BindReference`, `SK_ArrayInit`, `SK_StdInitializerList`, etc.), failure reasons, overload results, fix-its, and execution/diagnosis entry points (`Perform`, `Diagnose`).
- Dependencies/configuration: deeply coupled to AST/Sema/overload resolution, Objective-C ARC attributes, OpenCL address spaces, constructors, conversions, initializer lists, and C++ reference binding/value category rules.
- Integration role: this is the abstraction Sema uses to decide whether an initialization is well-formed, how overload resolution applies, what conversions occur, and how to build the final AST expression. It also centralizes failure diagnostics and special cases like audited CF parameters or parenthesized aggregate init.
- Risks: this is high-complexity, rules-heavy code. Many enums are part of diagnostic table indexing contracts (`EntityKind`, `FailureKind`). `Step` owns pointers with manual destruction; wrong `StepKind` handling can leak or misinterpret union payloads. Language-mode and target-feature interactions are extensive.
- Study notes: read it in three passes: entity classification, syntactic kind, then sequence steps/failures. The step list is effectively a compact IR for initialization semantics.
