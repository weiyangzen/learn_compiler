# Research: sources/llvm-project/bolt/include/bolt/Utils/CommandLineOpts.h

## Purpose

`CommandLineOpts.h` declares BOLT-wide command-line option categories, option variables, parsers, and helper predicates. It centralizes externally visible CLI state used by BOLT rewrite, profile, instrumentation, heatmap, diff, relocation, and binary-analysis code.

## Important APIs and Data Structures

- `HeatmapModeKind` and `SplitFunctionsStrategy` enumerate heatmap behavior and function-splitting strategies.
- `HeatmapBlockSizes` and `HeatmapBlockSpecParser` parse heatmap block-size specifications.
- Extern option categories include `BoltCategory`, `BoltDiffCategory`, `BoltOptCategory`, `BoltRelocCategory`, `BoltOutputCategory`, `AggregatorCategory`, `BoltInstrCategory`, `HeatmapCategory`, and `BinaryAnalysisCategory`.
- Extern options cover alignment, aggregation, Arm SPE, BAT, profiles, instrumentation, hot code/data, hugify, output filenames, sections, debug updates, strict mode, verbosity, splitting, and pointer-auth gadget scanning.
- `processAllFunctions()` and `shouldDumpDot()` provide derived option decisions.
- `ProfileFormatKind` selects fdata or YAML output in aggregation mode.
- `GadgetKindBitmask` defines pointer-auth scanner masks.

## Control Flow

LLVM's command-line library owns parsing and storage. Other BOLT components read these externs after options are parsed to decide pipeline behavior, diagnostics, output layout, profile handling, and optional analyses.

## Dependencies

The header depends on `llvm/Support/CommandLine.h` and forward-declares `BinaryFunction`. It also exposes `llvm::bolt::BoltRevision`.

## Integration Points

Nearly every BOLT subsystem reads these options: `RewriteInstance`, `BinaryContext`, runtime libraries, profile readers/writers, heatmap tooling, instrumentation, and pass registration.

## Risks

Because this header exposes global mutable option state, behavior can depend on parse order and hidden defaults. Adding options requires matching definitions elsewhere. Derived helpers must stay consistent with direct option reads or components may disagree on which functions to process or dump.

## Test and Build Signals

Build signals include one definition for each extern option and parser. Behavioral signals include correct command-line parsing, expected defaults, valid heatmap block parsing, split-strategy selection, pointer-auth mask handling, and consistent `processAllFunctions()` decisions across rewrite modes.
