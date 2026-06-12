# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique-cxx11.cpp

## Purpose
This test verifies `modernize-make-unique` behavior in C++11, where `std::make_unique` is not part of the standard library.

## Important APIs/Data Structures
- RUN uses `%check_clang_tidy -std=c++11`.
- The file includes `<memory>` and contains a simple `std::unique_ptr<int>(new int(1))`-style pattern.
- Fix expectations keep `<memory>` stable.

## Control Flow
The check runs in a pre-C++14 mode and must avoid suggesting standard `std::make_unique` unless its configuration and language support allow it.

## Dependencies
It depends on C++11 language mode and clang-tidy's standard-version gating.

## Integration Points
This integrates make-unique with language-standard awareness. It complements C++14-or-later tests where `make_unique` is available.

## Risks
Emitting a C++14-only replacement in C++11 would break builds. Conversely, too-strict gating could block configured custom factory use in other tests.

## Test/Build Signals
Passing requires the C++11 `%check_clang_tidy` run to match the file's expected no-op or limited behavior and keep include fixes stable.
