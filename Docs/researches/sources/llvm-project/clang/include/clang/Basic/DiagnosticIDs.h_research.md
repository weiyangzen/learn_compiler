# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticIDs.h

Source group: `group-004789-98c8daba6fe4`
Grouped report: `Docs/researches/groups/group-004789-98c8daba6fe4_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticIDs.h`
- Purpose: public core interface for diagnostic identity, default mapping, severity/classification, category lookup, warning-group lookup, and custom diagnostic registration.
- Important symbols/config: `diag::Severity`, `diag::Flavor`, `DiagnosticMapping` bitfield state plus `serialize()/deserialize()`, `DiagnosticIDs::Level`, `DiagnosticIDs::Class`, `CustomDiagDesc`, `GroupInfo`, and the `DIAG_SIZE_*` / `DIAG_START_*` partition constants that reserve numeric ID ranges per subsystem.
- Dependencies: includes generated `DiagnosticCommonInterface.inc` after the `DIAG_START_*` constants, plus `DiagnosticCategories.h`, LLVM support types, and forward declarations for `DiagnosticsEngine`, `LangOptions`, and `SourceLocation`.
- Integration role: this is the bridge from generated diagnostic tables to runtime behavior. It answers “what is this diagnostic”, “how is it mapped”, “what flag controls it”, “what category/stable ID does it have”, and “should it be suppressed in system headers/macros”.
- Risks: the numeric range constants must stay consistent with generated tables; `DiagnosticMapping` is compact/serialized state, so bit layout changes are sensitive; the old `getCustomDiagID(Level, StringRef)` API is explicitly called out as unsafe because most custom diagnostics lack a warning group and user control.
- Study notes: separate three concepts clearly: diagnostic numeric ID, diagnostic class (`NOTE`/`WARNING`/`ERROR`/etc.), and mapped severity after user/pragma policy. Also note that group control is runtime state via `GroupInfos`, not hardcoded into callers.
