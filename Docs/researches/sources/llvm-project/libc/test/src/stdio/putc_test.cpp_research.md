# Research: sources/llvm-project/libc/test/src/stdio/putc_test.cpp

## Purpose
This unit test verifies `LIBC_NAMESPACE::putc` on a real file stream. It covers successful byte-at-a-time writes, readback through `fread`, clean stream state through `ferror`, and failure when attempting to write to a file opened read-only.

## Important APIs/data structures
The central API under test is `putc(int, FILE *)`. The test also uses `fopen`, `fclose`, `fread`, and `ferror` from LLVM libc, plus the `FILE` stream type and `APPEND_LIBC_TEST` test-path macro.

## Control flow
The test opens `testdata/putc_output.test` in write mode, iterates over the `simple` string including its terminator, and expects each `putc` call to return `0`. It then closes and reopens the file in read mode, reads back the non-null payload, compares it to the source string, checks that the stream has no error, and finally expects a write attempt on the read-only stream to fail with a negative result.

## Dependencies
The file depends on LLVM libc stdio entry point headers for file open/close, reading, error inspection, and `putc`. Assertions come from `test/UnitTest/Test.h`.

## Integration points
The test exercises integration between the character output path, file buffering, file mode enforcement, and later bulk reads from the same filesystem artifact. It also depends on the test harness expanding `APPEND_LIBC_TEST` into an isolated writable path.

## Risks
The expected success value for `putc` is `0`, while conventional libc `putc` returns the written character; this is intentional for this implementation or test snapshot but is a compatibility-sensitive signal. The test writes the string terminator but only reads back the visible characters, so terminator persistence is not directly asserted.

## Test/build signals
The build signal is a single `LlvmLibcPutcTest.WriteToFile` unit test. Passing indicates basic file-backed `putc` behavior works for write streams and reports failure on a read-only stream.
