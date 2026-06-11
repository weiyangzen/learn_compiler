# Research: sources/llvm-project/clang/lib/APINotes/APINotesYAMLCompiler.cpp

Source group: `group-004819-2173a2f8cfca`
Grouped report: `Docs/researches/groups/group-004819-2173a2f8cfca_research.md`

## `sources/llvm-project/clang/lib/APINotes/APINotesYAMLCompiler.cpp`
- Purpose: defines the YAML schema for APINotes and compiles it into binary APINotes via `APINotesWriter`.
- Important symbols: many `llvm::yaml` `ScalarEnumerationTraits` / `MappingTraits` specializations define the schema; local structs such as `Module`, `TopLevelItems`, `Class`, `Method`, `Property`, `Function`, `Tag`, `Typedef`, `Namespace`, `Versioned`, and `Param` model parsed YAML; `YAMLConverter` performs semantic conversion and validation.
- Dependencies: `APINotesWriter.h`, `Types.h`, LLVM YAML and diagnostics support, `StringSet` for duplicate detection, `VersionTuple`, and `FileEntry` metadata passed through to the writer.
- Integration role: this is the textual frontend of the APINotes system. `compileAPINotes` parses YAML, validates it, converts it to APINotes model objects, and emits the binary format; `parseAndDumpAPINotes` is a round-trip/debug helper.
- Risks: some parsed fields are visibly dropped during conversion. `SwiftSafety` is accepted on `Property`, `Field`, `GlobalVariable`, and `EnumConstant` YAML nodes but not copied into output objects here. `Module.Availability` and `Module.SwiftInferImportAsMember` are parsed but unused in visible conversion code. Duplicate detection is local to each collection pass, so semantics across version blocks deserve scrutiny.
- Study notes: parameter position `-1` is the implicit `self` / `this`; selector parsing enforces a trailing `:` for argument-taking Objective-C methods; tag conversion creates both tag metadata and a corresponding tag context so nested fields/methods/tags can be attached.
