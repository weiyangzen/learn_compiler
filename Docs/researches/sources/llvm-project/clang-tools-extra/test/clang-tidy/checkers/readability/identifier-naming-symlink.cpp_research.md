# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-symlink.cpp

## Purpose
This test verifies `readability-identifier-naming` behavior when a header is included through a symlinked path. It ensures configuration and fix-it application still work when the physical config file and included header path differ.

## Important APIs/Data Structures
The source includes `test.h` from a temporary symlinked build directory and defines `foo`, which returns `global_const`. The expected fix renames that header-provided constant to `kGlobalConst`.

## Control Flow
The lit setup creates a temporary directory, copies the symlink fixture, creates `build/test.h` as a symbolic link to `include/test.h`, and runs clang-tidy with a header filter and config file from the include directory.

## Dependencies
Dependencies include POSIX symlink support, `%check_clang_tidy`, `ln -s`, the `Inputs/identifier-naming/symlink` fixture, and `--config-file`. The test is marked unsupported on Windows.

## Integration Points
It integrates clang-tidy config discovery, header filtering, symlink path handling, and fix-it generation for identifiers declared outside the main file.

## Risks
Path canonicalization changes can make the header filter miss the symlinked header or apply the wrong configuration. Running under multiple standards could mutate the copied header more than once, so the test pins C++20.

## Test/Build Signals
The `RUN:` sequence and `CHECK-MESSAGES`/`CHECK-FIXES` lines verify the diagnostic and replacement through the symlinked include path.
