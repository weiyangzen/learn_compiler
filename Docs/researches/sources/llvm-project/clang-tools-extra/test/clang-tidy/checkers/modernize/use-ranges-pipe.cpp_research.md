# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-ranges-pipe.cpp

## Purpose
This test verifies `modernize-use-ranges` handling of reverse iterators when the `UseReversePipe` option is toggled.

## Important APIs/Data Structures
The fixture includes a fake standard library header and a `std::vector<int>` reverse-iterator `std::find` call.

## Control Flow
The file runs twice: once with `UseReversePipe: true` and once without. The non-pipe fix uses `std::views::reverse(I)`; the pipe fix uses `I | std::views::reverse`.

## Dependencies
It depends on the local `Inputs/use-ranges/fake_std.h`, C++20 ranges syntax, include insertion for `<algorithm>` and `<ranges>`, and FileCheck suffixes.

## Integration Points
The test isolates the option controlling reverse-view spelling in fixes emitted by `modernize-use-ranges`.

## Risks
The check could ignore the option, produce a pipe expression without needed ranges support, or fail to insert required headers.

## Test/Build Signals
Passing requires the diagnostic and both suffix-specific fix forms.
