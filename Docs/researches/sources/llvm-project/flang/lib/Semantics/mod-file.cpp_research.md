# Research: sources/llvm-project/flang/lib/Semantics/mod-file.cpp

## Purpose

`mod-file.cpp` implements Flang semantic module-file serialization and loading. It turns semantic `Scope`/`Symbol` state for modules and submodules into Fortran-like `.mod` text with a compiler header and dependency checksums, and it reparses `.mod` files back into semantic scopes via normal name resolution. It also supports hermetic module files that embed non-intrinsic module dependencies in one serialized stream.

## Important APIs/Data Structures

- `ModHeader` defines the `.mod` file byte-order mark, magic string, checksum field width, dependency line prefix, and header lengths.
- `ModFileWriter` methods serialize a module: `WriteAll`, `Write`, `WriteClosure`, `GetAsString`, `PutSymbols`, `PutSymbol`, `PutDerivedType`, `PutSubprogram`, `PutUse`, `PutEntity`, and directive helpers.
- `ModFileReader::Read` locates, verifies, parses, and resolves a module or submodule file and returns the created or existing `Scope`.
- `SubprogramSymbolCollector` computes the minimal symbol/import set needed to reproduce a subprogram interface inside a module file.
- Static helpers include checksum handling (`ComputeCheckSum`, `CheckSumString`, `ExtractCheckSum`, `VerifyHeader`), safe file replacement (`MkTemp`, `WriteFile`, `FileContentsMatch`), dependency harvesting, symbol collection, and submodule parent discovery.

## Control Flow

Writing starts at `ModFileWriter::WriteAll`, which traverses child scopes from the global scope and calls `WriteOne` for module scopes. `Write` skips already-written modules, computes submodule naming, calls `PutSymbols` to fill writer buffers, optionally expands hermetic dependencies, then writes the final string through `WriteFile`. `GetAsString` drains the `needs_`, `uses_`, `useExtraAttrs_`, `decls_`, and `contains_` buffers into one module or submodule body.

`PutSymbols` prepares rename-only USEs for out-of-module expression dependencies, gathers symbols and used modules, writes dependency modules first unless hermetic output is active, emits symbol declarations, USE statements, OpenMP requirements, and equivalence sets, then restores prior rename state. `PutSymbol` dispatches by symbol details and delegates to derived type, subprogram, generic, USE, namelist, common block, object, procedure, type parameter, OpenMP reduction, and mapper serialization paths.

Reading starts in `ModFileReader::Read`. It checks already-loaded scopes and hermetic scopes, builds the module-file path, configures parser options, searches non-intrinsic and intrinsic module directories, verifies magic and checksum, parses the file as a module file, resolves embedded hermetic modules first when present, records dependency hashes, then resolves the requested program unit into the global or intrinsic module scope. Submodules recurse through their parent submodule chain when needed.

## Dependencies

This file depends on semantic state from `Scope`, `Symbol`, `ModuleDetails`, `DerivedTypeDetails`, `SubprogramDetails`, `UseDetails`, `GenericDetails`, `ObjectEntityDetails`, `ProcEntityDetails`, `MapperDetails`, `UserReductionDetails`, attributes, and semantic tools. It uses parser infrastructure for module-file parsing and unparsing (`parser::Parsing`, `parser::Unparse`, `parser::LocateSourceFile*`), evaluation utilities for expression symbol collection and Fortran rendering, LLVM raw streams, memory buffers, filesystem primitives, and OpenMP clause/directive naming.

## Integration Points

- `SemanticsContext` supplies module directories, language features, diagnostics, parse-tree storage, folding context, search directories, module dependency storage, hermetic scope state, and output rename maps.
- Module reading integrates with `ResolveNames`, so `.mod` content follows the same name-resolution path as parsed source after prescan/parse validation.
- Module writing integrates with dependency management by writing `!need$` lines for used modules with intrinsic/non-intrinsic markers and hashes.
- OpenACC/OpenMP declarative metadata is serialized through directive and requirement emitters so downstream readers reconstruct directive-related semantic state.
- `WriteClosure` supports unparse-with-symbols and hermetic-like closure output by recursively emitting used non-intrinsic modules without checksum dependency lines.

## Risks

- Serialization order is semantically significant. Symbol sorting, generic/namelist deferral, derived type component ordering, DEC structure emission, and subprogram interface collection all need to preserve enough source order to reparse correctly.
- Checksums use an internal FNV-style content hash. Any formatting change in emitted module text changes dependency hashes and can affect rebuild behavior.
- Hermetic module files create nested temporary global scopes during reading; incorrect restoration of `currentHermeticModuleFileScope` or folding module names could leak state across module reads.
- USE renaming logic depends on detecting collisions, host association, generics, and module ownership. Mistakes can produce module files that parse but refer to the wrong symbol.
- Submodule loading has several paths: existing submodule scopes, direct module parent, recursive submodule parent, and ancestor-specific file names. Regressions can be hard to diagnose from a single failed `USE`.
- The writer intentionally suppresses or rewrites some attributes, such as implicit `SAVE`, `PUBLIC`, `EXTERNAL`, and submodule `PRIVATE`; changing those filters risks invalid module-file source.

## Test/Build Signals

Important signals are semantic tests that compile modules, submodules, generic interfaces, derived types with bindings/finals, USE renames, OpenACC/OpenMP declarations, CUDA attributes, DEC structures, Cray pointers, common/equivalence blocks, and hermetic module outputs. Build-level signals include unchanged `.mod` files not being rewritten, dependency hash mismatch diagnostics, corrupt or wrong-compiler module-file diagnostics, and successful rebuilds when dependency hashes match. Because `.mod` text is reparsed, failures often appear as parser or name-resolution diagnostics rather than writer-side errors.
