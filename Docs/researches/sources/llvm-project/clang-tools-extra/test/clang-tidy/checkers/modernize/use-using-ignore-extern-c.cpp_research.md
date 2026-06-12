# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-using-ignore-extern-c.cpp

## Purpose
This file verifies `modernize-use-using.IgnoreExternC`, ensuring typedefs inside `extern "C"` blocks can be intentionally skipped while C++ linkage typedefs are still modernized.

## Important APIs/Data Structures
The file contains two linkage blocks. `extern "C"` declares `typedef int NewInt;`; `extern "C++"` declares `typedef int InExternCPP;`.

## Control Flow
There is no runtime flow. The source is a minimal linkage-context test. The check should ignore the C-linkage typedef and diagnose/fix the C++-linkage typedef.

## Dependencies
The RUN line invokes `%check_clang_tidy` with `modernize-use-using.IgnoreExternC: true` and an include path argument. The file itself has no includes.

## Integration Points
This integrates with linkage-specification detection in `modernize-use-using`. It confirms the option is scoped specifically to `extern "C"` and not to all linkage blocks.

## Risks
Incorrectly rewriting C-linkage typedefs may affect C ABI-facing headers. Conversely, skipping all extern blocks would miss valid `extern "C++"` modernizations.

## Test/Build Signals
The only expected diagnostic and fix-it is `using InExternCPP = int;`. The absence of a diagnostic for `NewInt` is the key negative signal.
