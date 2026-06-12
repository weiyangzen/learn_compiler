# Research: sources/llvm-project/libc/utils/hdrgen/tests/expected_output/type_guarding.h

## Purpose
Golden expected output for hdrgen integration tests, capturing the exact generated header content for comparison.

## Important APIs/Data Structures
- Include guard macros: `_LLVM_LIBC_TYPE_GUARDING_H`.
- Includes: `__llvm-libc-common.h`, `llvm-libc-macros/float16-macro.h`, `llvm-libc-macros/size_t-macro.h`, `llvm-libc-types/myType.h`, `stdint.h`, `llvm-libc-types/float16.h`, `llvm-libc-types/size_t.h`, `llvm-libc-types/ssize_t.h`.
- Defines/macros: `_LLVM_LIBC_TYPE_GUARDING_H`.
- CLC or declaration symbols observed: None visible in this file.

## Control Flow
The file is not executed; `test_integration.py` compares generated output against this golden text to validate hdrgen behavior.

## Dependencies
- Header/include dependencies: `__llvm-libc-common.h`, `llvm-libc-macros/float16-macro.h`, `llvm-libc-macros/size_t-macro.h`, `llvm-libc-types/myType.h`, `stdint.h`, `llvm-libc-types/float16.h`, `llvm-libc-types/size_t.h`, `llvm-libc-types/ssize_t.h`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Golden output can become stale when generator formatting or ordering changes. Byte-for-byte comparisons make intentional updates explicit but can also fail on harmless whitespace churn.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
