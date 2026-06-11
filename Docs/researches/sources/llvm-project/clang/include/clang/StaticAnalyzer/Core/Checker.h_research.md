# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Checker.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Checker.h`
- Purpose: Defines the checker registration model, callback adapter templates, checker frontend/backend split, checker-family support, and event dispatch helpers.
- Important symbols/configuration: callback wrapper namespaces `check` and `eval` with adapter templates/classes (`ASTDecl`, `PreStmt`, `PostCall`, `Bind`, `RegionChanges`, `PointerEscape`, `Event`, `Assume`, `Call`, etc.); `CheckerFrontend`, `CheckerBackend`, `CheckerBase`, `Checker<...>`, `CheckerFamily<...>`, `EventDispatcher<EVENT>`, `ImplicitNullDerefEvent`.
- Dependencies: Uses `CheckerManager`, program points, SVals, call wrappers, and LLVM casting.
- Integration role: This is the type-level glue that lets a checker class advertise supported callbacks and be registered into `CheckerManager` without handwritten trampoline code.
- Risks: Many adapters assume the checker implements precisely named methods like `checkPreStmt`, `evalCall`, `checkPointerEscape`; signature mismatches fail at compile time but behavior can still be subtle. `CheckerFrontend::enable()` encodes enabled/disabled state solely by presence of a `CheckerNameRef`.
- Study notes: The frontend/backend split matters: a single `CheckerFamily` backend can expose multiple user-facing checker frontends, while simple `Checker<...>` is both.
