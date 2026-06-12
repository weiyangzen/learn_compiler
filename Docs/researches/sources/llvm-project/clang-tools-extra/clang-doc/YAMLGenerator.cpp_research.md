# Research: sources/llvm-project/clang-tools-extra/clang-doc/YAMLGenerator.cpp

## Purpose
Implements the YAML output generator for clang-doc by defining LLVM YAML traits for representation types and registering a `yaml` generator.

## Important APIs/Data Structures
Key pieces are `MappingTraits` for `NamespaceInfo`, `RecordInfo`, `FunctionInfo`, `EnumInfo`, `TypedefInfo`, `Reference`, `Location`, `CommentInfo`, template types, and scalar traits for `SymbolID` and quoted strings. `YAMLGenerator::generateDocumentation` and `generateDocForInfo` are the generator entry points.

## Control Flow
`generateDocumentation` iterates the reduced info map, chooses `index.yaml` for the global namespace or `<USR>.yaml` otherwise, opens an output stream, and delegates to `generateDocForInfo`. The latter dispatches on `InfoType` and streams the typed object through LLVM YAML output.

## Dependencies
Depends on `Generators.h`, `Representation.h`, LLVM YAML traits, raw streams, and path/file support through generator usage. It uses LLVM sequence traits for `ArrayRef` and intrusive `DocList`.

## Integration Points
Registered through `GeneratorRegistry::Add<YAMLGenerator>`, so `clang-doc --format=yaml` finds it by name. It consumes merged infos from `ClangDocMain.cpp` and representation fields populated by serialization.

## Risks
The YAML mapping is not exhaustive for all newer representation fields: concepts, variables, friends, constraints, prototypes, mangled names, documentation filenames, and some child collections are omitted or ignored. YAML input traits exist for some types, but output is the practical path. Path naming by USR differs from HTML/MD link naming and must stay consistent with downstream consumers.

## Test/Build Signals
Tests should verify emitted YAML for namespaces, records, functions, enums, typedefs, comments, templates, bases, and quoted strings. Build requires LLVM YAML support and the generator registry anchor to be linked.
