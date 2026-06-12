# Research: sources/llvm-project/libc/test/src/stdio/snprintf_test.cpp

## Purpose
This file tests behavior specific to `LIBC_NAMESPACE::snprintf`, leaving shared formatting coverage to `sprintf_test.cpp`. It focuses on truncation, null output with zero size, exact non-truncated output, and overflow of the return count.

## Important APIs/data structures
The primary API is `snprintf(char *, size_t, const char *, ...)`. It uses `LIBC_NAMESPACE::cpp::numeric_limits<int>::max()` for an overflow case, plus errno-aware assertions through `ErrnoCheckingTest`.

## Control flow
`CutOff` writes into fixed buffers with sizes smaller than the formatted output and verifies the return value is the would-have-written length while the buffer is truncated and null-terminated. It also verifies `snprintf(nullptr, 0, ...)` is allowed and handles an `INT_MIN` dynamic width case. `NoCutOff` verifies exact output when the buffer is large enough. `CharsWrittenOverflow` formats with a width of `INT_MAX` plus extra text and expects a negative result with errno failure.

## Dependencies
The test includes `src/stdio/snprintf.h`, errno checking helpers, errno setter matchers, and the LLVM libc test framework.

## Integration points
This file validates the bounded writer layer on top of the shared printf formatter. It is a key integration point for the standard `snprintf` contract: counted output, truncation, null output pointer rules, and overflow signaling.

## Risks
The `char buff[0]` overflow case relies on compiler support for zero-length arrays or project-specific tolerance. Very large width handling can be sensitive to integer overflow checks in formatter internals.

## Test/build signals
The three `LlvmLibcSNPrintfTest` tests should pass when bounded formatting correctly reports lengths, preserves truncation semantics, and sets failure state on count overflow.
