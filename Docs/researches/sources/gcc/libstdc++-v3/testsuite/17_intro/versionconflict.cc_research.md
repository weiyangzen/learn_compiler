# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/versionconflict.cc

## Purpose
This preprocess test ensures that including `<bits/stdc++.h>` and then `<version>` does not trigger feature-test macro redefinition conflicts when system-header testing is enabled.

## Important APIs/Data Structures
The file defines `_GLIBCXX_TESTING_SYSHDR` and includes the aggregate header plus `<version>`. There are no runtime symbols.

## Control Flow
The preprocessor expands both headers under `-Werror`; any duplicate or conflicting feature-test macro definition causes failure.

## Dependencies
Dependencies are `<bits/stdc++.h>`, `<version>`, and warning-as-error preprocess execution.

## Integration Points
It protects one of the densest include paths in libstdc++ from self-conflicting feature-test macro definitions.

## Risks
Preprocess-only scope; it detects macro conflicts but not semantic issues behind the macros.

## Test/Build Signals
Preprocess signal: // { dg-do preprocess }; // { dg-additional-options "-Werror" }.
