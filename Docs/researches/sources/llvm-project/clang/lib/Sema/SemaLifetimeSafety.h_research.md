# Research: sources/llvm-project/clang/lib/Sema/SemaLifetimeSafety.h

Source group: `group-004973-c7e9ccb02eed`
Grouped report: `Docs/researches/groups/group-004973-c7e9ccb02eed_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaLifetimeSafety.h`
Purpose: Sema-facing adapter for Clang’s lifetime safety analysis. It translates analysis findings into concrete Sema diagnostics, notes, and fix-its, and exposes a lightweight “is this analysis enabled?” gate.

Important symbols and behavior:
- `IsLifetimeSafetyEnabled(Sema&, const Decl*)` checks either `LangOpts.DebugRunLifetimeSafety` or whether any lifetime-safety warning diagnostics are enabled at the declaration location. This avoids running/reporting analysis when all related warnings are ignored.
- `LifetimeSafetySemaHelperImpl` implements `LifetimeSafetySemaHelper` and is the bridge from abstract analysis events to `Sema::Diag(...)`.
- Reporting methods cover the main hazard classes:
  - `reportUseAfterScope`, `reportUseAfterReturn`, `reportUseAfterInvalidation` for dangling uses after scope exit, return, invalidation, or delete.
  - `reportDanglingField`, `reportDanglingGlobal`, `reportInvalidatedField`, `reportInvalidatedGlobal` for escaping references tied to fields/globals later dangling or invalidated.
  - `reportLifetimeboundViolation`, `reportMisplacedLifetimebound`, `suggestLifetimeboundToParmVar`, `suggestLifetimeboundToImplicitThis` for `[[clang::lifetimebound]]` diagnostics and fix-it suggestions.
  - `reportNoescapeViolation` for `noescape` parameters escaping via return, field, or global storage.
  - `addLifetimeBoundToImplicitThis` delegates to `Sema` mutation support.
- Several overloads distinguish expression-based issues from parameter-based issues so diagnostics can point either to an expression use site or a parameter declaration range.
- Suggestion helpers use `Lexer::getLocForEndOfToken` and, for trailing-return methods, `Lexer::findPreviousToken` to choose syntactically valid attribute insertion points.

Dependencies and integration:
- Depends on the lifetime analysis framework headers `LifetimeAnnotations.h` and `LifetimeSafety.h`, Clang diagnostics (`DiagnosticSema.h`), lexical token utilities (`Lexer.h`), and `Sema.h`.
- The class is purely a reporting shim: the actual lifetime analysis is elsewhere; this file is where analysis results become end-user warnings and automated annotation suggestions.
- Diagnostic IDs are hardcoded here, so this header must track the lifetime-safety diagnostics inventory in `DiagnosticSema`.

Risks and tricky areas:
- Fix-it placement is syntax-sensitive, especially unnamed parameters, parameters with default arguments, and methods with trailing return types; incorrect insertion points would yield broken source rewrites.
- `IsLifetimeSafetyEnabled` enumerates warning IDs manually, so adding new lifetime warnings elsewhere without updating this list could silently suppress expected analysis.
- The helper assumes relevant attributes exist in some reporting paths (`assert` on `LifetimeBoundAttr` retrieval); misuse by the analysis layer would trip assertions in debug builds.

Study notes:
- This file is best read as the diagnostic contract for the lifetime analysis subsystem: each method corresponds to one class of finding the analysis can emit.
- When tracing a warning, start from the diagnostic ID used here, then map back to the analysis callback that invokes the helper.
- Because this is a header-only implementation, changes here affect all users at include time and should stay lightweight and semantically aligned with the underlying analysis API.
