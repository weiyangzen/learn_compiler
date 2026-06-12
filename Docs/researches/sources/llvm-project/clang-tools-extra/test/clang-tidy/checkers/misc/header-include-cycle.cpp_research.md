# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/header-include-cycle.cpp

## Purpose
exercises cycle detection in user headers, self-inclusion handling, ignored-file filtering, and system-header suppression.

## Important APIs/Data Structures
- macro `MAIN_GUARD`
- include "header-include-cycle.cpp"
- include <header-include-cycle.first-d.hpp>
- include <header-include-cycle.first.hpp>
- include <header-include-cycle.self-d.hpp>
- include <header-include-cycle.self-o.hpp>
- include <header-include-cycle.self.hpp>
- option `misc-header-include-cycle.IgnoredFilesList`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-header-include-cycle`. The test invokes `clang-tidy` directly so it can control temporary include trees, explicit check lists, configuration, or diagnostic output piping. `FileCheck` then verifies diagnostic text, note ordering, fix output, or the absence of unexpected messages. The source is parsed with local fixtures and inline declarations that create the AST/preprocessor cases the check must classify. The first command is `rm -rf %t.dir/misc-header-include-cycle-headers`.

## Dependencies
Includes: `"header-include-cycle.cpp"`, `<header-include-cycle.first-d.hpp>`, `<header-include-cycle.first.hpp>`, `<header-include-cycle.self-d.hpp>`, `<header-include-cycle.self-o.hpp>`, `<header-include-cycle.self.hpp>`, `<header-include-cycle.self-n.hpp>`, `<header-include-cycle.first-s.hpp>`, `<header-include-cycle.self-s.hpp>`, `<header-include-cycle.self-e.hpp>`. It depends on nearby `Inputs` fixtures for deterministic headers and symbol surfaces. The inline clang-tidy configuration controls option-sensitive behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-header-include-cycle`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`. Configuration integration covers `misc-header-include-cycle.IgnoredFilesList`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-header-include-cycle` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Include search order and fixture contents are part of the contract; renaming or moving fixtures can hide the intended case.

## Test/Build Signals
- Source has 60 lines, 12 `RUN:` directives, 16 `CHECK` references, 10 includes, 1 macros, and 0 extracted declarations.
- Harness/mode signals: `clang-tidy`, `FileCheck`.
- Representative expected warning: :[[@LINE-1]]:10: warning: direct self-inclusion of header file 'header-include-cycle.cpp' [misc-header-include-cycle]
- Diagnostic note ordering is part of the expected output.
