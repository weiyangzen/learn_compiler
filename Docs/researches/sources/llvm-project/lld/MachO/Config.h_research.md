# Research: sources/llvm-project/lld/MachO/Config.h

## Purpose
Defines the global Mach-O linker configuration object and related enums/helpers. It is the central typed store for command-line options, inferred platform behavior, symbol export rules, LTO settings, section/segment rewrites, BP ordering, ICF mode, and output metadata.

## Important APIs and Data Structures
Important types include `PlatformInfo`, `NamespaceKind`, `UndefinedSymbolTreatment`, `ICFLevel`, `ObjCStubsMode`, `SectionAlign`, `SegmentProtection`, `SymbolPatterns`, `SymtabPresence`, and `Configuration`. `encodeVersion()` packs `VersionTuple`s into Mach-O load-command form. `SymbolPatterns` stores literal and glob symbol filters. `config` is declared as `extern std::unique_ptr<Configuration>`.

## Control Flow
This header has minimal runtime control flow. Inline helpers expose `Configuration::arch()` and `platform()`. `Driver.cpp` allocates `config`, parses arguments, fills fields, and later stages read them to decide layout, linking, stripping, synthetic sections, LTO, exports, and diagnostics.

## Dependencies
Includes BP section-ordering specs, LLVM ADT containers, Mach-O platform/architecture types, cache pruning, glob patterns, text API targets, and version tuples.

## Integration Points
Almost every Mach-O linker component consumes `config`. Architecture files read output type and Objective-C stub mode. Driver utilities use search roots and dependency settings. ICF, BP ordering, writer, synthetic sections, dead stripping, and export trie generation all consult fields here.

## Risks
The struct is broad and many fields must be initialized by the driver before use. Some booleans have target- or platform-dependent defaults, so moving initialization order can change behavior. `SymbolPatterns` separates literal and glob matching; forgetting to use both can mishandle exports. Global mutable state needs cleanup between repeated `link()` invocations.

## Test and Build Signals
Build failures reveal missing type dependencies. Behavioral tests should cover platform defaults, `-undefined`, `--icf`, Objective-C stub mode, LTO flags, symbol export/unexport lists, rpaths, section renames, BP flags, and deterministic output toggles.
