# Research: sources/llvm-project/clang/lib/Frontend/SARIFDiagnostic.cpp

Source group: `group-004919-c973824737b9`
Grouped report: `Docs/researches/groups/group-004919-c973824737b9_research.md`

## `sources/llvm-project/clang/lib/Frontend/SARIFDiagnostic.cpp`
Purpose: converts Clang diagnostics into SARIF rules/results/locations. This is the renderer implementation behind SARIF diagnostic output.

Important symbols/configuration:
- `SARIFDiagnostic : DiagnosticRenderer`.
- `emitDiagnosticMessage(...)` builds a `SarifRule` from the diagnostic stable ID and legacy IDs, maps severity with `addDiagnosticLevelToRule(...)`, and appends a `SarifResult`.
- `RelatedLocationsCache` stores include/import stack entries until the next primary diagnostic.
- `getSarifLocation(...)` converts `FullSourceLoc`/`PresumedLoc` plus diagnostic ranges into SARIF-compatible `CharSourceRange`s.
- `emitFilename(...)` honors `DiagOpts.AbsolutePath`; on Windows it normalizes with `remove_dots`, elsewhere it uses `FileManager::getCanonicalName`.

Dependencies and integration role:
- Depends on Clang diagnostic/source infrastructure and SARIF model types from `clang/Basic/Sarif.h`.
- Integrates with a `SarifDocumentWriter` supplied by the printer; this file focuses on per-diagnostic transformation, not JSON serialization.

Behavior details:
- Primary location is derived from presumed line/column; extra ranges are only kept if they stay within the same expansion file.
- Column handling has an MSVC compatibility adjustment for Visual Studio 2010 and earlier.
- Include/import locations become SARIF related locations, preserving “included from” context.

Risks:
- Invalid or file-only locations are only partially handled; comments reference open FIXME items.
- `#line` handling is explicitly incomplete.
- `emitDiagnosticLoc(...)` and `emitBuildingModuleLocation(...)` are deliberately unimplemented and `assert(false)`.
- Range handling drops cross-file spans rather than approximating them.

Study notes:
- The stable-ID path is important: SARIF rules are keyed by diagnostic identity, not just message text.
- This file is mostly about location normalization and severity mapping; JSON document creation is elsewhere.
