# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/nodebug_on_aliases.cpp

## Purpose
Implements a clang-tidy check requiring _LIBCPP_NODEBUG on internal aliases and type-trait aliases.

## Important APIs/Data Structures
nodebug_on_aliases constructor, registerMatchers, check, local isPretty/isUgly matchers.

## Control Flow
Matchers bind typeAliasDecl nodes without NoDebug attributes: internal aliases with ugly names outside functions, and public type traits named type inside records without other public declarations. check emits diagnostics for each binding.

## Dependencies
Depends on clang-tidy APIs, nodebug_on_aliases.hpp, and utilities.hpp is_ugly_name.

## Integration Points
Registered as libcpp-nodebug-on-aliases and run over libc++ headers to keep debug info lean.

## Risks
Matcher complexity can misclassify aliases in unusual record contexts. The ugly-name policy is shared with utilities.hpp.

## Test/Build Signals
Clang-tidy diagnostics in lint tests are the signal.
