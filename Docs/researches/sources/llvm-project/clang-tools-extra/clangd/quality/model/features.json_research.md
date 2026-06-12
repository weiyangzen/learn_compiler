# Research: sources/llvm-project/clang-tools-extra/clangd/quality/model/features.json

## Purpose
This JSON file defines the feature schema for clangd's generated code-completion decision forest runtime. It tells the code generator which model inputs exist and how each should be represented in C++.

## Important APIs/Data Structures
The file is a JSON array of feature descriptors. Most features are numeric (`kind: "NUMBER"`), including deprecation, reserved-name, implementation-detail, reference count, name-in-context, file proximity, scope distance, sema scope, member, and type-match signals. Three features are enum bitsets: `SymbolCategory`, `ContextKind`, and `Scope`, each specifying a C++ enum type and required header.

## Control Flow
`CompletionModelCodegen.py` loads this file before `forest.json`. For each numeric feature it generates a float setter that stores an order-encoded `uint32_t`; for each enum feature it generates an unsigned setter that stores a `uint64_t` bitmask and adds the named header to the generated source.

## Dependencies
Enum feature descriptors depend on `Quality.h` and `clang/Sema/CodeCompleteConsumer.h`. The feature names must match names referenced by decision-tree nodes in `forest.json` and by clangd code that populates the generated example object.

## Integration Points
This schema is consumed at build time through `CompletionModel.cmake` and the Python generator. At runtime, generated setters and getters form the contract between completion-quality signal extraction and model inference.

## Risks
Renaming or removing a feature without updating `forest.json` or completion code will break generation or scoring. Enum values must fit the generator's 64-bit bitset representation. Numeric semantics are not documented in this file, so producers and model training must agree externally on scales and defaults.

## Test/Build Signals
The build should regenerate and compile the completion model whenever this file changes. Validation should check all features referenced by `forest.json` are declared here and all enum headers/types compile in generated code.
