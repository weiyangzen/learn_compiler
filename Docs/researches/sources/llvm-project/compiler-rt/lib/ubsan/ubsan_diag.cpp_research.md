# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_diag.cpp

## Purpose
This file implements UBSan diagnostic rendering, stack trace printing, error summaries, memory snippets, report scoping, symbolized locations, and suppressions.

## Important APIs/data structures
Key APIs include `__ubsan_default_suppressions`, `ubsan_GetStackTrace`, `getSymbolizedLocation`, `Diag` stream operators/destructor, `ScopedReport`, `InitializeSuppressions`, `IsVptrCheckSuppressed`, and `IsPCSuppressed`. Important structures include `Location`, `SourceLocation`, `Range`, `Diag::Arg`, `UndefinedBehaviorReport`, `SuppressionContext`, and sanitizer `AddressInfo`.

## Control flow
Diagnostics collect typed arguments, then `Diag::~Diag` renders location, severity, formatted message text, and optional memory snippets under the report mutex. `ScopedReport` initializes standalone runtime if needed, prints optional stack traces and summaries, dumps module maps when requested, and honors `halt_on_error`. Suppression initialization builds types from `ubsan_checks.inc`, parses files/defaults, and query functions match vptr type names, filenames, modules, functions, or source files.

## Dependencies
It depends on UBSan platform gates, diag/flags/init/monitor headers, sanitizer decorators, stack trace printer, symbolizer, suppressions, and `ubsan_checks.inc`.

## Integration points
UBSan handlers create `ScopedReport` and `Diag` objects to print runtime errors. Sanitizer common consumes summaries and symbolized locations. Suppressions are used by handlers to skip selected reports.

## Risks
`Diag` prints in its destructor, so report mutex scope and object lifetime matter. Memory snippet printing must check accessibility before reading process memory. Macro-generated error type mappings must stay aligned with `ErrorType`. Suppression fast paths avoid symbolization unless necessary; changing them can affect performance.

## Test/build signals
UBSan lit tests validate diagnostic text, summaries, stack traces, suppressions, and memory snippets. Builds where `CAN_SANITIZE_UB` is false should exclude this implementation through preprocessor gating.
