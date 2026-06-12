# Research: sources/llvm-project/lld/COFF/DriverUtils.cpp

## Purpose
`DriverUtils.cpp` keeps the COFF linker's driver helpers out of the main driver. It parses many link.exe-style options, constructs embedded or side-by-side manifests, converts Windows resource files to COFF, creates the option table from `Options.td`, expands response/environment arguments, and parses `.drectve` records.

## Important APIs and Data Structures
The main methods are `LinkerDriver::parseNumbers`, `parseVersion`, `parseGuard`, `parseSubsystem`, `parseMerge`, `parseSection`, `parseSectionLayout`, `parseDosStub`, `parseFunctionPadMin`, `parseDependentLoadFlags`, `parseManifest`, `parseManifestUAC`, `parseSwaprun`, `parseSameAddress`, `parseExport`, `checkFailIfMismatch`, `convertResToCOFF`, and manifest construction helpers. `ArgParser::parse`, `parseDirectives`, `addLINK`, `tokenize`, and `COFFOptTable` define command-line parsing behavior. Local helper types include `Executor` for running `mt.exe` and `TemporaryFile` for manifest merging.

## Control Flow
Option parsing methods split joined option strings, validate values, and write results directly into `ctx.config`. Manifest generation builds a default XML document, merges user XML internally when `WindowsManifestMerger` is available, or shells out to `mt.exe`, then optionally writes a `.res` resource buffer. Resource conversion parses `.res` buffers and `.rsrc` object sections through `WindowsResourceParser`, reports duplicate resources according to configuration, and emits a COFF object buffer. `ArgParser::parse` first parses enough to choose response-file quoting, injects `%LINK%` and `%_LINK_%` unless ignored, expands response files, reparses, saves non-input command-line args for PDB records, handles `/WX`, diagnostics coloring, unknown arguments, and compatibility warnings.

## Dependencies
This file depends on `COFFLinkerContext`, `Driver`, `Symbols`, common LLD error/memory helpers, LLVM option parsing, `CommandLine`, `Program`, `Process`, COFF/object/resource support, and the Windows manifest merger. It consumes generated `Options.inc`, which is produced from `Options.td`.

## Integration Points
The driver uses these routines while interpreting command-line options and object-file directives. `convertResToCOFF` feeds generated object buffers back into the file pipeline. Manifest resource buffers become linker inputs or side-by-side files. The parsed option table is the authoritative source used by `ArgParser`, and `ctx.config.argv` is later consumed by PDB generation for linker module records.

## Risks
Most routines intentionally mimic link.exe, so small behavior changes can break compatibility. Manifest handling has platform-sensitive fallback behavior through `mt.exe` and temporary files. Resource duplicate handling differs for MinGW and `/force:multipleres`. Option parsing writes global configuration directly, so partial validation failures can leave state changed before diagnostics stop the link.

## Test and Build Signals
Useful signals include COFF driver option tests for `/manifest`, `/section`, `/merge`, `/export`, `/failifmismatch`, `/guard`, response-file quoting, `%LINK%` expansion, and resource conversion tests. Build failures often appear as missing generated `Options.inc` or API mismatches in LLVM option/resource/manifest libraries.

