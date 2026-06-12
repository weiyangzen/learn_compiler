# Research: sources/llvm-project/bolt/lib/Utils/CommandLineOpts.cpp

## Purpose

`CommandLineOpts.cpp` defines BOLT-wide LLVM command-line option categories, global option variables, parsing support for heatmap block sizes, and a small policy helper deciding whether all functions should be processed.

## Important APIs and Data Structures

- `llvm::bolt::BoltRevision` is initialized from generated `VCSVersion.inc` when available.
- Global mode variables include `opts::HeatmapMode` and `opts::BinaryAnalysisMode`.
- Option categories include `BoltCategory`, `BoltDiffCategory`, `BoltOptCategory`, `BoltRelocCategory`, `BoltOutputCategory`, `AggregatorCategory`, `BoltInstrCategory`, `HeatmapCategory`, and `BinaryAnalysisCategory`.
- `cl::opt` and `cl::list` definitions cover generic BOLT options, optimization options, aggregation options, instrumentation options, output options, heatmap options, and hidden/debug controls.
- `HeatmapBlockSpecParser::parse()` parses comma-separated block sizes with optional `k`, `m`, or `g` binary suffixes.
- `processAllFunctions()` returns the global policy derived from `aggregate-only`, `use-old-text`, and `strict`.

## Control Flow

Most work happens during static initialization of LLVM command-line option objects. The heatmap parser splits the argument on commas, parses the numeric prefix, parses an optional size suffix via a regex-checked helper, shifts to bytes, and enforces that each zoom-out size is larger than and a multiple of the previous size. On invalid input it reports parser errors through the owning `cl::Option`.

`processAllFunctions()` is a simple runtime query: aggregate-only mode disables full processing, while `--use-old-text` or strict mode enables processing of all functions. Otherwise it returns false.

## Dependencies

The file depends on `bolt/Utils/CommandLineOpts.h`, the generated `VCSVersion.inc`, LLVM's command-line support, and `llvm/Support/Regex.h`. Enumerations such as `HeatmapModeKind`, `SplitFunctionsStrategy`, and `ProfileFormatKind` are declared in the corresponding header.

## Integration Points

All BOLT tools and passes that include command-line options use the globals defined here. Instrumentation, aggregation, heatmap generation, profile output, debug-section updating, relocation behavior, function splitting, verbosity, and output naming are controlled through this module. The CMake utility target generates the revision include consumed here.

## Risks

Because options are globals, duplicate definitions across linked tools would fail at startup. Hidden options still affect behavior and must remain synchronized with consuming passes. The heatmap parser assumes monotonic multiples; relaxing that contract would require heatmap consumers to handle arbitrary zoom scales. `processAllFunctions()` is intentionally narrow, so new modes that require all functions must update it explicitly.

## Test and Build Signals

Build signals include successful inclusion of `VCSVersion.inc` and no duplicate LLVM command-line registrations. Test signals include option-parsing tests for heatmap suffixes and invalid multiples, smoke tests for `--strict`, `--use-old-text`, aggregation-only runs, instrumentation option combinations, and version reporting that includes `BoltRevision` when VCS data is available.
