# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-multiple-styles.cpp

## Purpose
This test validates per-file configuration lookup for `readability-identifier-naming`. It compares behavior with `GetConfigPerFile` enabled and disabled while including headers from two style directories.

## Important APIs/Data Structures
The source includes `global-style1/header.h` and `global-style2/header.h`, then defines `goodStyle` and `bad_style`. The copied header tree contains separate `.clang-tidy` style expectations for functions and main-like parameter handling.

## Control Flow
The `RUN:` setup copies input headers to a temporary directory, runs clang-tidy once with parent config inheritance and per-file config enabled, then runs again with it disabled. The source body calls functions from both headers so fix-its can differ between modes.

## Dependencies
Dependencies include shell setup commands in lit, `%check_clang_tidy`, `%theaders`, `InheritParentConfig`, `GetConfigPerFile`, `-header-filter='.*'`, and C++11 mode to avoid multiple standard reruns mutating headers twice.

## Integration Points
This is an integration test for clang-tidy configuration discovery across main files and headers.

## Risks
Header mutation makes repeated execution fragile, which is why the test pins `-std=c++11` and refreshes copied inputs. Config inheritance mistakes can make header diagnostics use the wrong style.

## Test/Build Signals
The `ENABLED`, `DISABLED`, and `SHARED` FileCheck suffixes distinguish expected diagnostics and fixes for each mode.
