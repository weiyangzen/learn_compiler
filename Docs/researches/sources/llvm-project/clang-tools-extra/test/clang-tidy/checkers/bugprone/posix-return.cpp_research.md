# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/posix-return.cpp

## Purpose
This C++ test validates `bugprone-posix-return`, which catches comparisons that assume selected POSIX and pthread APIs return `-1` on failure even though they return non-negative status codes.

## Important APIs and Data Structures
Important declarations include `posix_fadvise`, `posix_fallocate`, `posix_madvise`, `posix_memalign`, `posix_spawn`, `posix_spawnp`, `pthread_create`, `pthread_attr_setaffinity_np`, `pthread_attr_setschedpolicy`, `pthread_attr_init`, and `pthread_yield`. It also defines `ZERO` and `NEGATIVE_ONE` macros.

## Control Flow
The test warns for `< 0`, `>= 0`, equality/inequality against `-1`, reversed operands, and macro spellings for recognized global C-linkage functions. The no-warning section covers `posix_openpt`, valid comparisons such as `<= 0` or `== 1`, and namespace/member functions with the same names.

## Dependencies
It depends on C++ declarations with `extern "C"`, macro preservation in fix-its, and the check's allowlist of POSIX status-return APIs.

## Integration Points
It integrates POSIX convention modeling with comparison rewriting and name-resolution safeguards.

## Risks
Risks include warning on unrelated namespaced/member functions, failing to preserve macro operands in fixes, or misclassifying APIs that actually can return `-1`.

## Test/Build Signals
Signals are warnings/fixes changing impossible `< 0` checks to `> 0`, warnings for always-true `>= 0`, warnings for `-1` comparisons, and no diagnostics in the namespace/member shadowing cases.
