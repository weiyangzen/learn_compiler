# Research: sources/llvm-project/lld/ELF/Driver.cpp

## Purpose

`Driver.cpp` is the main control plane for the lld ELF linker. It owns the top-level `elf::link` entry point, command-line orchestration, input discovery, target inference, configuration validation, LTO coordination, symbol-table finalization, section aggregation, optimization passes, and the final call to write the ELF output.

## Important APIs and Data Structures

- `elf::link(...)` creates a fresh `Ctx`, initializes diagnostics, `LinkerScript`, `SymbolTable`, and invokes `ctx.driver.linkerMain`.
- `LinkerDriver::linkerMain(...)` parses arguments, handles early informational modes, reads configuration, initializes LLVM targets, creates input files, infers the ELF machine, validates options, and dispatches to the templated `link<ELFT>`.
- `LinkerDriver::addFile`, `addLibrary`, `createFiles`, and `loadFiles` convert command-line inputs, archives, DSOs, bitcode, linker scripts, and binary blobs into `InputFile` subclasses.
- `LinkerDriver::link<ELFT>` is the central linking pipeline after the ELF class and endianness are known.
- Helper policy readers such as `getICF`, `getBuildId`, `getPackDynRelocs`, `getZSeparate`, `getZStartStopVisibility`, `getTarget2`, `getStrip`, and many option-specific parsers populate `ctx.arg`.
- LTO structures include `BitcodeCompiler`, `ctx.bitcodeFiles`, `ltoObjectFiles`, and `WrappedSymbol` for `--wrap` handling.
- Global state flows through `Ctx`, `ctx.arg`, `ctx.symtab`, `ctx.script`, `ctx.inputSections`, `ctx.objectFiles`, `ctx.sharedFiles`, and synthetic section holders under `ctx.in`/`ctx.out`.

## Control Flow

Startup begins in `elf::link`, which allocates the driver context, attaches the script and symbol table, records the program name, and calls `linkerMain`. `linkerMain` uses `ELFOptTable` to parse options, handles `--help`, `-v`, `--version`, and `--reproduce`, then calls `readConfigs` and `checkZOptions`. If a real link remains, it initializes LLVM, calls `createFiles`, infers the machine from inputs if `-m` did not specify it, runs `setConfigs`/`checkOptions`, and invokes the correct `ELFT` specialization.

Input creation is intentionally split. `addFile` reads a resolved path, classifies it by magic, and queues a `LoadJob` unless the file is a linker script. `createFiles` walks command-line arguments, maintains command-line state such as `--whole-archive`, `--as-needed`, `--push-state`, and library groups, and then calls `loadFiles`. `loadFiles` expands queued jobs, including scanning all archive members, creating lazy archive members when appropriate, constructing `SharedFile` objects for DSOs, and preserving group and archive metadata.

`link<ELFT>` first seeds undefined symbols, parses input files into the symbol table, handles archive extraction triggers, applies versioning and exclusion rules, and compiles bitcode if LTO is present. After symbol resolution, it aggregates live input sections, records dependencies, reads security notes, creates the target and synthetic sections, splits merge and `.eh_frame` sections, runs garbage collection, combines exception sections, assigns output sections through the linker script, optionally performs ICF, optionally reads call graph profiles, and finally calls `writeResult<ELFT>`.

## Dependencies

This file depends heavily on the rest of the ELF linker: `Config.h`, `ICF.h`, `InputFiles.h`, `InputSection.h`, `LTO.h`, `LinkerScript.h`, `MarkLive.h`, `OutputSections.h`, `ScriptParser.h`, `SymbolTable.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, and `Writer.h`. It also uses lld common support for argument parsing, diagnostics, filesystem helpers, memory allocation, strings, and version reporting, plus LLVM object, LTO, command-line, compression, path, parallelism, target initialization, tar reproduction, and time-trace facilities.

## Integration Points

`Driver.cpp` is the integration hub for ELF linking. It consumes parsed options from `DriverUtils.cpp` through `ELFOptTable`, creates file objects implemented in `InputFiles.cpp`, delegates section and symbol work to linker script and symbol-table code, calls `markLive` for garbage collection, calls `doIcf` from `ICF.cpp`, calls `combineEhSections` after `.eh_frame` parsing support, invokes target-specific setup via `setTarget`, and hands final layout/output to `Writer.cpp`.

## Risks

The driver order is semantically sensitive. Moving archive extraction, version processing, LTO compilation, `--exclude-libs`, `--wrap`, common-symbol replacement, GC, `.eh_frame` combination, or ICF can change symbol resolution and output ABI. Parallel file loading relies on only thread-safe construction paths or explicit locking for `BitcodeFile`/fat LTO saver use. Option validation is target-specific and must avoid accepting combinations that later passes cannot support. LTO is especially fragile because new input files after LTO can invalidate symbol assumptions, which this file explicitly diagnoses.

## Test and Build Signals

Build signals include successful compilation of all four ELF specializations and no stale option IDs from `Options.inc`. Runtime signals include passing lld ELF tests for archives, groups, linker scripts, response/reproduce files, target emulations, `-z` policies, LTO/ThinLTO, `--wrap`, symbol versions, `--exclude-libs`, GC, ICF, call graph sorting, `.eh_frame` handling, and final output writing across 32/64-bit and little/big-endian targets.
