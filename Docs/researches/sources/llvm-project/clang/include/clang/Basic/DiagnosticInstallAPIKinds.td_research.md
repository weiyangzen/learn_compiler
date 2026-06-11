# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticInstallAPIKinds.td

Source group: `group-004789-98c8daba6fe4`
Grouped report: `Docs/researches/groups/group-004789-98c8daba6fe4_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticInstallAPIKinds.td`
- Purpose: TableGen source for InstallAPI-specific diagnostics, split into command-line and verification categories.
- Important symbols/config: `let Component = "InstallAPI"`, category blocks `"Command line"` and `"Verification"`, error/warning pairs such as `err_library_missing_symbol` vs `warn_library_missing_symbol`, and `InGroup<InstallAPIViolation>` for policy-controlled warnings.
- Dependencies: relies on group names from `DiagnosticGroups.td`, diagnostic class templates like `Error<...>` / `Warning<...>`, and feeds generated `DiagnosticInstallAPIInterface.inc`.
- Integration role: defines the user-visible verification contract for comparing headers / symbol metadata / load commands against dynamic libraries. The warning-group binding makes InstallAPI verification selectively enforceable.
- Risks: many diagnostics exist in error+warning twin forms with identical text, so caller choice directly changes whether verification is advisory or hard-fail; string text embeds domain semantics like re-exports, install names, allowable clients, and shared-cache flags, so wording stability matters for tests/tools.
- Study notes: the visible pattern is “same structural mismatch, two severities”. That suggests InstallAPI callers likely select strict vs permissive verification modes by choosing which diagnostic ID to emit, not by rewriting messages.
