# Research: sources/llvm-project/lld/ELF/Driver.h

## Purpose

`Driver.h` declares the small public interface shared by the ELF driver and its utility implementation. It exposes command-line option parsing, generated option IDs, help/response-file helpers, and library/script search helpers used by driver and input-file code.

## Important APIs and Data Structures

- `struct Ctx` is forward declared as the central linker context passed to all helpers.
- `class ELFOptTable : public llvm::opt::GenericOptTable` wraps the generated ELF option table and provides `parse(Ctx &, ArrayRef<const char *>)`.
- The `enum` beginning with `OPT_INVALID` imports generated `OPT_*` IDs from `Options.inc`.
- `printHelp(Ctx &)` emits ELF linker help.
- `createResponseFile(const llvm::opt::InputArgList &)` reconstructs an argument file for `--reproduce`.
- `findFromSearchPaths`, `searchScript`, `searchLibraryBaseName`, and `searchLibrary` resolve files using `ctx.arg.searchPaths`, sysroot, and ELF `-l` naming rules.

## Control Flow

Consumers include this header, instantiate `ELFOptTable`, and call `parse` before reading individual `OPT_*` entries from the returned `InputArgList`. The generated enum gives both `Driver.cpp` and `DriverUtils.cpp` a shared vocabulary for options. Search helper declarations allow `Driver.cpp` to resolve `-l` inputs and allow `InputFiles.cpp` to resolve dependent-library records without depending on utility implementation details.

## Dependencies

The header depends only on `lld/Common/LLVM.h`, `llvm/ADT/StringRef.h`, `llvm/Option/ArgList.h`, `<optional>`, and generated `Options.inc`. Its low dependency surface keeps driver utilities callable from multiple ELF source files without pulling in the full driver implementation.

## Integration Points

`DriverUtils.cpp` implements every function and method declared here. `Driver.cpp` uses `ELFOptTable`, option IDs, help printing, response-file creation, and library/script lookup. `InputFiles.cpp` uses `findFromSearchPaths` and `searchLibraryBaseName` for LLVM dependent libraries embedded in object files and bitcode.

## Risks

The generated `OPT_*` IDs must stay consistent with `Options.td` and `Options.inc`; stale generated files or missing include paths will break builds. Adding declarations here increases coupling into the driver layer, so helpers should remain argument/search oriented rather than exposing full linking internals. Search helper semantics affect both command-line libraries and autolinked dependent libraries, so small path-resolution changes can alter which archive or DSO is selected.

## Test and Build Signals

Build signals include successful generation and inclusion of `Options.inc`, compilation of both `Driver.cpp` and `DriverUtils.cpp`, and no duplicate or missing `OPT_*` IDs. Behavioral signals include correct parsing of known and unknown options, valid help output, accurate response files for `--reproduce`, and matching library/script search behavior for direct `-l`, `INPUT()`, `--version-script`, and dependent-library cases.
