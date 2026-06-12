# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseRangesCheck.h

## Purpose
Declares the modernize ranges check wrapper around the shared `utils::UseRangesCheck` engine.

## Important APIs/Data Structures
`UseRangesCheck` derives from `utils::UseRangesCheck`, overrides replacer-map construction, free begin/end methods, reverse descriptor, language support, and option storage. It stores `UseReversePipe`.

## Control Flow
The base utility performs matching and rewriting; this class supplies standard algorithm metadata and requires C++20.

## Dependencies
Includes `../utils/UseRangesCheck.h`.

## Integration Points
Registered as `modernize-use-ranges`. The header comment documents replacing standard iterator algorithms with ranges versions.

## Risks
Because behavior is inherited, regressions may occur in the utility layer outside this file; this file’s metadata still controls which algorithms are transformed.

## Test/Build Signals
Build validates compatibility with the utility base class. Tests should verify the C++20 gate and the `UseReversePipe` option.
