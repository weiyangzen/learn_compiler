# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/bool-pointer-implicit-conversion.cpp

## Purpose
Tests `bugprone-bool-pointer-implicit-conversion`, warning when a `bool *` is tested as a pointer where dereferencing was likely intended.

## Important APIs/Data Structures
Uses functions returning `bool*`, boolean helpers, templates, macros, member pointers, anonymous structs, and fix-its that insert `*`. Key macros include `#define TESTMACRO if (b || F())`, `#define CHECK(b) \`. Representative declarations: `bool *SomeFunction();`; `void SomeOtherFunction(bool*);`; `bool F();`; `void G(bool);`; `template <typename T>`.

## Control Flow
The test warns on simple pointer checks, logical conjunctions, field accesses, and member checks, while suppressing cases where the pointer is used, dereferenced, deleted, passed to a pointer function, negated, produced by a call, hidden in macros, or template-dependent. The source has 104 lines, 8 CHECK directives, and 4 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-bool-pointer-implicit-conversion %t`

## Integration Points
Defines conservative fix-it behavior for suspicious bool-pointer conditions. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Dereference fixes can be unsafe when null checks are intentional. The checker relies on later pointer use to distinguish intended null checks from mistaken bool tests.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 4 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 8 total CHECK lines.
