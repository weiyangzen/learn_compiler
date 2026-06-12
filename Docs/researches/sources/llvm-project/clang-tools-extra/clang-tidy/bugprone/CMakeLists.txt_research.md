# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CMakeLists.txt

Purpose
- Builds the static `clangTidyBugproneModule` library and declares its LLVM/Clang dependencies.
- Lists implementation files for bugprone checks and links them with clang-tidy infrastructure.

Important APIs/data structures
- Sets `LLVM_LINK_COMPONENTS` to `support` and `FrontendOpenMP`.
- Uses `add_clang_library(clangTidyBugproneModule STATIC ...)` with source files and `LINK_LIBS`/`DEPENDS` clauses.
- Uses `clang_target_link_libraries()` to link against Clang libraries including AST, ASTMatchers, Lex, Sema, Tooling, Transformer, and flow-sensitive analysis libraries.

Control flow
- CMake processes the source list to compile each `.cpp` into the static module.
- The target links against `clangTidy` and `clangTidyUtils`, then private Clang component libraries.

Dependencies
- Depends on generated targets `omp_gen` and `ClangDriverOptions`.
- Must be consistent with includes and registrations in `BugproneTidyModule.cpp`.

Integration points
- Source entries for this work item include assignment/selection, bad-signal, bitwise pointer cast, bool pointer conversion, branch clone, capturing-this, casting-through-void, chained comparison, command processor, pointer-to-member comparison, copy-constructor checks, CRTP constructor accessibility, dangling handle, overaligned new, derived-method shadowing, dynamic static initializers, easily swappable parameters, empty catch, exception checks, float loop counter, fold init type, and forward-declaration namespace.

Risks
- Duplicate entries are present for some files such as `IncorrectEnableIfCheck.cpp`, `ReturnConstRefFromParameterCheck.cpp`, `SuspiciousStringviewDataUsageCheck.cpp`, and `SwitchMissingDefaultCaseCheck.cpp`; depending on build-system behavior, duplicates may be benign or may deserve cleanup.
- Adding a check requires updates both here and in module registration.
- Missing private libraries usually appear as link errors from matcher, lexer, or analysis APIs.

Test/build signals
- The authoritative validation is configuring and building clang-tools-extra with this target.
- `ninja clangTidyBugproneModule` or the larger clang-tidy target should catch source-list and link dependency drift.
