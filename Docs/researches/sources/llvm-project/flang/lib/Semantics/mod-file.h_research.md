# Research: sources/llvm-project/flang/lib/Semantics/mod-file.h

## Purpose

`mod-file.h` declares the semantic module-file reader and writer interface used by Flang. It exposes the small public surface needed to write all modules from a semantic context, write a dependency closure to a stream, and read a module or submodule file into semantic scopes.

## Important APIs/Data Structures

- `ModFileWriter` owns references and output buffers used while emitting module text. Public methods are `WriteAll`, `WriteClosure`, and `set_hermeticModuleFileOutput`.
- `ModFileReader` exposes `Read(SourceName, std::optional<bool> isIntrinsic, Scope *ancestor, bool silent)`.
- Writer buffers are split by module-file section: `needsBuf_`, `usesBuf_`, `useExtraAttrsBuf_`, `declsBuf_`, and `containsBuf_`, each wrapped by an `llvm::raw_string_ostream`.
- Writer state tracks nested DEC structures and fields, used non-intrinsic modules, whether the current symbol is a submodule, and whether hermetic output is enabled.
- Private writer methods mirror the serialization categories: whole scopes, individual symbols, entities, object/procedure declarations, derived types, DEC structures, type parameters, reductions, subprograms, generics, USE statements, attributes, and directives.

## Control Flow

The header shows a staged writer design. Public `WriteAll` drives traversal from `SemanticsContext`; private `WriteAll(const Scope &)`, `WriteOne`, and `Write(const Symbol &)` narrow that traversal to module symbols. `PutSymbols` gathers and emits scope contents into section buffers, while `GetAsString` assembles those buffers into final module-file text. `WriteClosure` shares the same symbol serialization but writes recursively to a provided stream.

The reader has one public operation, `Read`, which takes a module/submodule source name, an intrinsic/non-intrinsic hint, an optional ancestor scope for submodules, and a `silent` diagnostic flag. Private `Say` centralizes contextual diagnostics for read, parse, use, and checksum failures.

## Dependencies

The header depends on semantic attributes and symbols, parser `CharBlock` and message types, `SemanticsContext`, `Scope`, and LLVM raw streams. It forward declares parser and semantic classes to keep includes small, but it includes `attr.h`, `symbol.h`, and `raw_ostream.h` because the class layout uses `Attrs`, `UnorderedSymbolSet`, and `llvm::raw_string_ostream`.

## Integration Points

- `SemanticsContext` is the ownership and service hub for both reading and writing.
- `SourceName` is aliased to `parser::CharBlock`, matching symbol names and diagnostics used throughout semantic analysis.
- `WriteClosure` accepts an external `llvm::raw_ostream` and a caller-owned set of already-written non-intrinsic modules, which makes it usable outside normal filesystem module emission.
- The hermetic setter configures writer behavior without exposing the implementation details of dependency closure discovery.

## Risks

- The writer object is stateful. Section buffers, DEC tracking sets, used module sets, and `isSubmodule_` must be cleared or restored correctly by the implementation between symbols.
- Public API calls are not obviously reentrant or thread-safe because they mutate shared writer buffers and `SemanticsContext` rename state.
- Adding a new `Symbol` detail kind or directive feature requires updating private serialization methods in the implementation; this header’s dispatch list is a useful coverage map.
- `Read` combines lookup, file IO, parsing, checksum validation, and name resolution behind one API, so callers must interpret a null `Scope *` as a broad class of possible failures unless diagnostics are enabled.

## Test/Build Signals

Compile-time coverage should catch signature drift against callers in semantic analysis and unparsing. Runtime signals come from module and submodule semantic tests: successful `.mod` generation, successful `USE` of generated modules, correct silent behavior for speculative reads, and correct handling of intrinsic versus non-intrinsic modules. Hermetic module-file tests should exercise `set_hermeticModuleFileOutput` and `WriteClosure`-style closure emission.
