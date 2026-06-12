# Research: sources/llvm-project/lld/ELF/DriverUtils.cpp

## Purpose

`DriverUtils.cpp` contains small support routines for the ELF linker driver. It builds the generated option table, parses command-line and response-file arguments, prints help, creates reproducible response files, and searches for libraries or scripts in configured search paths.

## Important APIs and Data Structures

- Generated option tables are materialized through `Options.inc` as `OptionStrTable`, `OptionPrefixesTable`, and `optInfo`.
- `ELFOptTable::ELFOptTable()` constructs `GenericOptTable` from those generated tables.
- `ELFOptTable::parse(Ctx &, ArrayRef<const char *>)` expands response files, normalizes LTO plugin options, handles diagnostic color, reports missing arguments, and diagnoses unknown options with nearest-option suggestions.
- `printHelp(Ctx &)` prints all ELF options and the compatibility “supported targets: elf” line.
- `createResponseFile(...)` rewrites command-line arguments into a `--chroot .` response file suitable for `--reproduce` archives.
- `findFromSearchPaths`, `searchLibraryBaseName`, `searchLibrary`, and `searchScript` implement path and `-l` lookup.

## Control Flow

Parsing starts with a preliminary `ParseArgs` pass so `--rsp-quoting` can decide how response files should be tokenized. `cl::ExpandResponseFiles` expands `@file` arguments, `concatLTOPluginOptions` turns separated `--plugin-opt value` spelling into `--plugin-opt=value`, and the final parse produces the `InputArgList` used by the driver. After parsing, color diagnostics are configured, missing arguments are reported, and unknown options are emitted with suggestions.

`createResponseFile` iterates over parsed arguments and writes a normalized command line. Input and path-taking options are rewritten relative to the reproduction root when files exist; output-like paths are reduced to basenames to avoid requiring empty directories in the tar archive. Search helpers append candidate names to search directories, respecting `=` as a sysroot-relative prefix. `searchLibrary` supports both `-l:filename` and conventional `libname.so`/`libname.a` lookup.

## Dependencies

This file depends on `Config.h`, `Driver.h`, lld common context/reproduce helpers, LLVM option parsing, command-line response expansion, filesystem and path support, time tracing, host triple detection, and `<optional>`. Its generated option data comes from `Options.inc`, which is produced from ELF `Options.td`.

## Integration Points

`Driver.cpp` calls `ELFOptTable::parse`, `printHelp`, `createResponseFile`, `searchLibrary`, and `searchScript` during startup and input processing. `InputFiles.cpp` calls `searchLibraryBaseName` and `findFromSearchPaths` when resolving embedded dependent-library records. `--reproduce` tar creation in the driver relies on `createResponseFile` producing paths that match files added through lld’s reproduce machinery.

## Risks

Response-file parsing is platform-sensitive because Windows and POSIX quoting differ. Incorrect plugin-option concatenation can break LTO compatibility with gold-style invocations. Reproduction path rewriting must not rewrite non-file strings as paths, while output path stripping must preserve enough information to rerun the link inside the archive. Search order is ABI-visible: changing `.so` versus `.a` priority or sysroot handling can change link results.

## Test and Build Signals

Build signals include successful inclusion of generated `Options.inc` in all required macro modes. Test signals include option parsing diagnostics, nearest-option suggestions, `@response` expansion under POSIX and Windows quoting modes, `--plugin-opt` spelling compatibility, `--reproduce` archive replay, `-L`/`--sysroot` path lookup, `-lfoo`, `-l:foo`, and linker-script search behavior.
