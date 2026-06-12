# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/redundant-casting.cpp

## Purpose
This regression test validates llvm-redundant-casting detection for casts and isa-family checks that are statically guaranteed by the source expression type.

## Important APIs/Data Structures
- Checker under test: `llvm-redundant-casting`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`, `mlir`, `magic`.
- Types modeled: `A`, `B`, `C`, `testCastTemplateIgnoreStruct`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`.
- Macros modeled: `CAST_FUNCTION`.
- Callable declarations/examples include: `testCast`, `testDynCast`, `testCastOrNull`, `testCastIfPresent`, `testDynCastOrNull`, `testDynCastIfPresent`, `testCastNonDeclRef`, `testUpcast`, `testDowncast`, `testUpcastTransitive`, `testCastInLLVM`, `testCastPointer`.
- Expected diagnostics are encoded with 45 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 23 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:11: warning: redundant use of 'cast' [llvm-redundant-casting]`
- `CHECK-MESSAGES: :[[@LINE-2]]:25: note: source expression has type 'A'`
- `CHECK-FIXES: A& a1 = value;`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-std=c++17-or-later`, `-fno-delayed-template-parsing`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-redundant-casting`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.
- Note output is part of the integration contract, usually tying a warning to a declaration or source expression.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy -std=c++17-or-later %s llvm-redundant-casting %t -- -- -fno-delayed-template-parsing`.
- FileCheck signal includes 45 diagnostic marker(s), 23 fix marker(s), 22 note-related marker(s).
- Local size signal: 297 source line(s).
