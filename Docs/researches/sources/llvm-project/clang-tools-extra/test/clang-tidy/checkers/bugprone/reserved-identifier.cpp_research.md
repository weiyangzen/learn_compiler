# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/reserved-identifier.cpp

## Purpose
This is the main C++ test for `bugprone-reserved-identifier`, covering macros, namespaces, classes, members, globals, functions, aliases, template parameters, headers, keywords, and macro conflicts.

## Important APIs and Data Structures
Important constructs include identifiers beginning with uppercase-after-underscore, double underscores, internal double-underscore runs, global-namespace underscore names, and safe trailing-underscore names. It includes user and system header fixtures with `-header-filter=''`.

## Control Flow
The test walks through groups of invalid declarations and expected fixes, then includes no-warning examples. It also checks non-fixable cases such as keyword conflicts, macro conflicts, identifiers made only of underscores, and numeric macro names.

## Dependencies
It depends on local include directories, system include marking, macro handling, and C++ identifier reservation rules.

## Integration Points
It integrates reserved-name diagnostics with fix-it generation across declaration kinds and preprocessor macros.

## Risks
Risks include changing source that cannot be safely fixed, warning inside excluded headers, or mishandling global-namespace-only reservation rules.

## Test/Build Signals
Signals are expected warnings and fixes for reserved identifiers, no warnings from headers under the empty header filter, and preserved source for non-fixable cases.
