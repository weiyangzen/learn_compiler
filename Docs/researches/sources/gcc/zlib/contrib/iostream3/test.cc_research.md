# Research: sources/gcc/zlib/contrib/iostream3/test.cc

## Purpose
This is the demonstration and smoke-test program for the modernized `iostream3` gzip stream wrappers.

## Important APIs/Data Structures
- Uses `gzifstream`, `gzofstream`, and the `setcompression(...)` manipulator from `zfstream.h`.
- Calls `rdbuf()->pubsetbuf(0,0)` to test buffered and effectively unbuffered modes.
- Uses standard C++ stream extraction helpers like `getline`.

## Control Flow
The program writes a short message to `test1.txt.gz`, prints the expected plaintext to stdout, then reopens that file and reads it back line-by-line while reporting the buffer's `in_avail()` count. It repeats the process with `test2.txt.gz` after disabling buffering and setting compression to `Z_NO_COMPRESSION`, exercising both buffer configurations and compression reconfiguration.

## Dependencies
- Depends on the `iostream3` wrapper implementation and standard `<iostream>`.
- Uses the local filesystem and external tools like `zcat`/`zless` only by suggestion in output text.

## Integration Points
- Serves as the canonical smoke test for open, write, read, close, buffer reconfiguration, and compression manipulation.
- Demonstrates that the wrapper can be reused for multiple files in one process.

## Risks
- The sample is manual and output-oriented, not an automated assertion suite.
- Buffering behavior is observed informally through `in_avail()`, so it may vary by implementation details.

## Test/Build Signals
- Successful creation and rereading of `test1.txt.gz` and `test2.txt.gz` are the main signals.
- The unbuffered path plus `Z_NO_COMPRESSION` exercise an important edge configuration of the wrapper.
