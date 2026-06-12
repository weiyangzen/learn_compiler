# Research: sources/llvm-project/clang-tools-extra/clangd/IncludeFixer.h

## Purpose
This header declares `IncludeFixer`, clangd's diagnostic recovery helper that suggests adding headers for missing symbols, incomplete types, and known standard-library requirements.

## Important APIs/data structures
- `IncludeFixer` is constructed with the current file path, shared `IncludeInserter`, symbol index, index request limit, and allowed include directive kind.
- `fix(DiagnosticsEngine::Level, const Diagnostic&)` returns possible include insertion fixes for one diagnostic.
- `unresolvedNameRecorder()` returns an `ExternalSemaSource` that records failed name lookups during Sema.
- `UnresolvedName` stores name, location, and candidate namespace scopes for later index lookup.
- Caches include `FuzzyFindCache` for unresolved-name requests and `LookupCache` for symbol-ID lookups, bounded by `IndexRequestLimit`.

## Control flow
Clients install the unresolved-name recorder during parsing and call `fix()` while converting clang diagnostics. `fix()` may use recorded unresolved-name state, incomplete type info from diagnostic arguments, or direct diagnostic-to-header mappings. Private helpers resolve symbols to ranked include candidates and generate edits through the shared inserter.

## Dependencies
The header depends on clangd diagnostics, headers, index interfaces and symbol types, clang diagnostics/source locations/types, `ExternalSemaSource`, clang tooling include directives, LLVM maps/strings/intrusive pointers, and optional/memory types.

## Integration points
`IncludeFixer` plugs into clangd's diagnostic pipeline. It relies on `IncludeInserter` having been populated with current includes, and on the symbol index containing include-header metadata. The directive mask allows the same logic to produce `#include` or `#import` fixes depending on language/context.

## Risks
The class stores mutable caches and request counts inside logically const methods, so concurrent use of a single instance would require external care. It tracks only the last unresolved name, which is a heuristic tied to diagnostic ordering. The index request limit is necessary for latency but can reduce completeness.

## Test/build signals
Tests should instantiate the class with fake indexes and inserters, verify cache limit behavior, unresolved-name recorder integration, directive filtering, and fix message/edit generation. Build signals include changes to clang diagnostic APIs, index request/slab types, and external Sema source ownership.
