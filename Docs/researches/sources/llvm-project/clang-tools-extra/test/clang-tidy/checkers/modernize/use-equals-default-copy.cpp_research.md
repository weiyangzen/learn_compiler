# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-copy.cpp

## Purpose
This regression test exercises `modernize-use-equals-default` on trivial copy constructors and copy-assignment operators. It validates in-class and out-of-line rewrites to `= default`, including templates, inheritance, comments, macro-generated declarations, and cases that must remain unchanged.

## Important APIs/Data Structures
The file defines many local structs such as `OL`, `IL`, `Qual`, `BF`, `BC`, `Template`, and dependent-template examples. These are test fixtures for special member functions, base/member copy behavior, references, const fields, virtual bases, comments, access control, and explicit instantiations.

## Control Flow
The test is declarative. `%check_clang_tidy` runs the check with `IgnoreMacros: false`, `-fno-delayed-template-parsing`, exceptions enabled, and a return-type warning demotion. `CHECK-MESSAGES` marks expected diagnostics and `CHECK-FIXES` verifies the rewritten declarations.

## Dependencies
It depends on the clang-tidy test harness, FileCheck comments, C++ parsing of special member functions, and Clang AST knowledge of trivial copy operations. It intentionally avoids external headers.

## Integration Points
This file integrates with the `modernize-use-equals-default` matcher and fix-it generation for `CXXConstructorDecl` and copy-assignment `CXXMethodDecl`. It also probes macro expansion handling through the check option.

## Risks
The main risks are false positives on non-trivial copying, broken formatting around comments and qualifiers, duplicate diagnostics from template instantiation, and unsafe fixes in macro or dependent contexts.

## Test/Build Signals
Passing signals are the exact warning count, successful `= default` replacements, preserved negative cases, and stable behavior under the configured parsing flags.
