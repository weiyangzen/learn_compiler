# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CallAndMessageChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CallAndMessageChecker.cpp`
- Purpose: builtin checker for bad calls and Objective-C messages: null/undef function pointers, null/undef C++ `this`, too few arguments, uninitialized arguments, uninitialized pointee payloads, undef ObjC receivers, and nil-receiver result hazards.
- Important symbols/config: `CallAndMessageChecker::CheckKind` enumerates independently configurable warning groups. `ChecksEnabled[]` and `ArgPointeeInitializednessComplete` are loaded from analyzer options in `registerCallAndMessageChecker`.
- Dependencies: many analyzer subsystems: call-event hierarchy (`CallEvent`, `CXXInstanceCall`, `CXXDeallocatorCall`, `ObjCMethodCall`), `BugReporter`, state assumptions, `LazyCompoundVal`, store/region managers, and target triple logic for nil-message return conventions.
- Integration role: central pre-call gatekeeper. It either reports and terminates, sinks silently when the corresponding warning is disabled, or records assumptions via `C.addTransition(State)`. It also models safe zero results for some Objective-C nil messages.
- Risks: behavior changes materially when options are disabled; some invalid paths are sunk without a visible report. Struct-field uninitializedness checks depend on lazy compound values and can miss cases. Nil-message modeling is architecture-sensitive and intentionally conservative for consumed expressions.
- Study notes: `PreVisitProcessArg` and `uninitRefOrPointer` are the main value-validation helpers. `FunctionsWithInOutPtrParam` is a noteworthy special-case table for C library APIs whose pointer parameters may be partially initialized.
