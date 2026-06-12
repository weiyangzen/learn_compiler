# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/prefer-static-over-anonymous-namespace.cpp

## Purpose
This regression test validates llvm-prefer-static-over-anonymous-namespace guidance for internal-linkage functions and variables, including optional variable checking.

## Important APIs/Data Structures
- Checker under test: `llvm-prefer-static-over-anonymous-namespace`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `int`, `typedef`, `MyClass`, `static`, `template`, `bool`, `void`, `TemplateClass`, `private`, `inline void`, `namespace`, `MyClassOutOfAnon`.
- Types modeled: `InstanceClass`, `MyClass`, `TemplateClass`, `OuterClass`, `NestedClass`, `MyClassOutOfAnon`, `TemplateClassOutOfAnon`.
- Macros modeled: `DEFINE_FUNCTION`, `DECLARE_VAR`, `INTERNAL_FUNC`.
- Callable declarations/examples include: `regularFunction`, `declaredFunction`, `staticFunction`, `MyClass`, `operator=`, `operator<`, `memberFunction`, `staticMemberFunction`, `memberDefinedInClass`, `staticMemberDefinedInClass`, `templateFunction`, `templateFunctionInClass`.
- Expected diagnostics are encoded with 50 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:6: warning: function 'regularFunction' is declared in an anonymous namespace; prefer using 'static' for restricting visibility [llvm-prefer-static-o...`
- `CHECK-MESSAGES: :[[@LINE-1]]:13: warning: place static function 'staticFunction' outside of an anonymous namespace`
- `CHECK-MESSAGES-VAR: :[[@LINE-1]]:5: warning: variable 'globalVariable' is declared in an anonymous namespace;`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-config`, `-fno-delayed-template-parsing`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-prefer-static-over-anonymous-namespace`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-prefer-static-over-anonymous-namespace %t -- -- -fno-delayed-template-parsing` `%check_clang_tidy -check-suffixes=,VAR %s llvm-prefer-static-over-anonymous-namespace %t -- \` plus 7 more `RUN` line(s).
- FileCheck signal includes 50 diagnostic marker(s).
- Local size signal: 290 source line(s).
