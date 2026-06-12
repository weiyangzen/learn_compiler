# Research: sources/llvm-project/libc/test/src/stdio/ungetc_test.cpp

## Purpose
This file tests `LIBC_NAMESPACE::ungetc` on file streams, including EOF handling, readback of a pushed character, behavior after seek, and invalid pushback states.

## Important APIs/data structures
The main API is `ungetc(int, FILE *)`. Supporting APIs are `fopen`, `fclose`, `fwrite`, `fread`, and `fseek`; `EOF` and `SEEK_SET` come from stdio macros.

## Control flow
The test first writes `"abcdef"` to a write-only stream and, outside GPU builds, expects `ungetc` on that unreadable stream to fail. It reopens the file as `r+`, checks that `ungetc(EOF, file)` returns `EOF`, reads and pushes back the first character, then reads the full content. After seeking to the start, it pushes `'z'`, verifies a second pushback fails on non-GPU builds, and reads `"zabcdef"`. It finally writes one byte and expects later pushback to fail on non-GPU builds.

## Dependencies
The file depends on LLVM libc stdio entry point headers, stdio macros, and the unit test framework. Some assertions are conditionally excluded for `LIBC_TARGET_ARCH_IS_GPU`.

## Integration points
The test ties ungetc to stream readability, file position, seek state, read/write transitions, and pushback buffer capacity. It also records platform-specific behavior differences through compile-time GPU guards.

## Risks
The behavior of multiple `ungetc` calls and pushback after writes can vary between libc implementations, which is why some checks are disabled for GPU targets. The test covers one-character pushback depth rather than arbitrary pushback capacity.

## Test/build signals
The build signal is `LlvmLibcUngetcTest.UngetAndReadBack`. Passing means the implementation satisfies the tested one-character pushback contract and state restrictions for the target.
