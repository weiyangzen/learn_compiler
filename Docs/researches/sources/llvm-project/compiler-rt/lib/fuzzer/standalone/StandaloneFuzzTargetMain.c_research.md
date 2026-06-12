# Research: sources/llvm-project/compiler-rt/lib/fuzzer/standalone/StandaloneFuzzTargetMain.c

## Purpose

`StandaloneFuzzTargetMain.c` provides a minimal non-fuzzing main program for libFuzzer-style targets. It feeds listed input files to `LLVMFuzzerTestOneInput()` one at a time, useful for reproducers when linking the full fuzzing engine is undesirable.

## Important APIs and Data Structures

- Declares `LLVMFuzzerTestOneInput(const unsigned char *data, size_t size)`.
- Declares optional weak `LLVMFuzzerInitialize(int *argc, char ***argv)`.
- `main()` handles initialization, file loading, callback execution, and progress logging.

## Control Flow

The program reports how many input files it will run, calls the optional initializer, then loops over `argv[1:]`. For each file, it opens the file, seeks to determine length, allocates exactly that many bytes, reads the full file, closes it, calls the fuzz target callback, frees the buffer, and prints completion.

## Dependencies

The file depends on C standard headers `assert.h`, `stdio.h`, and `stdlib.h`. It has no dependency on libFuzzer internal headers.

## Integration Points

It links directly with libraries exporting the libFuzzer target interface. It provides a simple reproducer runner parallel to the AFL and full libFuzzer drivers.

## Risks

Files are opened in text mode `"r"` rather than binary mode, which can matter on platforms with text translation. Assertions handle I/O failures, so release builds with disabled asserts would be less defensive. It performs no fuzzing, minimization, coverage collection, or artifact management.

## Test and Build Signals

Signals include startup and per-file progress lines, successful execution of known reproducer files, and target crashes reproducing without the full libFuzzer runtime.
