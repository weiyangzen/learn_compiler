# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print-custom.cpp

## Purpose
This test validates `modernize-use-std-print` with custom printf-like and fprintf-like function names.

## Important APIs/Data Structures
The file declares `myprintf`, `myfprintf`, namespaced variants, functions accepting non-string format parameters, and templated `fmt::printf`/`fmt::fprintf` declarations.

## Control Flow
The check runs in C++23-or-later mode with configured `PrintfLikeFunctions` and `FPrintfLikeFunctions`. Matching unused calls are rewritten to `std::print` or `std::println`, while ordinary `printf`/`fprintf` are intentionally left alone under custom settings.

## Dependencies
It depends on `<cstdio>`, `<string>`, function-name matching by qualified and unqualified names, format conversion, and return-value-use analysis.

## Integration Points
The file integrates custom name configuration, namespace/use-declaration lookup, `FILE *` argument preservation, unsupported format-parameter detection, and third-party `fmt` function matching.

## Risks
Risks include rewriting calls whose return value is used, matching unnamed or wrong declarations, converting wide or non-string format parameters, or ignoring custom function lists.

## Test/Build Signals
Passing requires expected `std::print`/`std::println` fixes for configured functions only, no fixes for return-value uses, and no crashes on unsupported format parameter types.
