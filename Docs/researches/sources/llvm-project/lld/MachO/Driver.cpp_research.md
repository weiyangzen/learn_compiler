# Research: sources/llvm-project/lld/MachO/Driver.cpp

## Purpose
Implements the Mach-O linker's main driver pipeline. It parses command-line options into `config`, loads input files, handles auto-linking and LTO, creates synthetic sections/symbols, performs dead stripping, ICF, literal folding, Objective-C processing, ordering, and finally writes the Mach-O output.

## Important APIs and Data Structures
Defines global `config` and `depTracker`. Major helpers include output-type selection, library/framework search, search path construction, LTO cache policy parsing, archive/deferred-file loading, LC_LINKER_OPTION resolution, target creation, platform-version parsing, defaults for chained fixups/data-const/signing, `SymbolPatterns` methods, `createFiles()`, `gatherInputSections()`, `handleExplicitExports()`, and `link()`.

## Control Flow
`link()` creates a `CommonLinkerContext`, installs cleanup, parses options, allocates configuration and symbol table, creates the target, fills every config field, initializes LLVM, loads inputs, handles reexports and LTO options, creates synthetic state, runs LTO, resolves auto-link options, replaces common symbols, parses order files, adds sectcreate/empty-section inputs, gathers sections, optionally generates codegen data, sorts by profile, runs dead-strip and Objective-C passes, folds literals and ICF, then writes LP64 or ILP32 output and dependency info. Early exits handle help/version, errors, ThinLTO index-only, and LLVM bitcode emission.

## Dependencies
This file orchestrates nearly all Mach-O modules: input files/sections, synthetic sections, target creation, LTO, symbol table, relocations, ICF, ObjC, writer, map/order/profile support, and LLVM object, option, filesystem, and target initialization APIs.

## Integration Points
It is the entry point exposed as `lld::macho::link()`. Architecture files are selected in `createTargetInfo()`. `DriverUtils.cpp` supplies parser, dylib, and dependency helpers. `Config.h` fields set here drive downstream behavior in every later stage.

## Risks
Initialization order is critical: platform and target must be known before target-dependent defaults; dead-strip and interposable flags must be set before sections/symbols are created. Deferred multithreaded input loading interacts with archive lazy symbols and Objective-C forcing. Auto-link warnings are delayed unless strict mode is set. Many options mimic ld64 behavior, so small default changes can cause compatibility regressions.

## Test and Build Signals
High-value signals include option compatibility tests, platform version errors, library/framework search, archive and `--start-lib` behavior, auto-linking, LTO/ThinLTO modes, export lists, dead strip, ObjC category merging, chained fixups defaults, BP sorting options, ICF modes, and final writer smoke tests for each supported architecture.
