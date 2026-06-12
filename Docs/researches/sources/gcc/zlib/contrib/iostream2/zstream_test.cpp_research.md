# Research: sources/gcc/zlib/contrib/iostream2/zstream_test.cpp

## Purpose
This file is the sample/test program for the `iostream2` zlib wrapper API.

## Important APIs/Data Structures
- Uses `ozstream` and `izstream` from `zstream.h`.
- Exercises binary string/object operators `<` and `>`, helper `read_string`, and formatted output via `<<`.
- Uses formatting manipulators like `setw`, `setfill`, and `setprecision`.

## Control Flow
The program writes three strings to `temp.gz` using binary insertion operators, reopens the file, reads them back using `read_string` and extraction operators, and prints the results. It then reopens the same file for text output and writes formatted text plus a floating-point value using the wrapper's `<<` path before freeing heap-allocated buffers.

## Dependencies
- Depends on `zstream.h` and an older C++ iostream environment with `<iomanip.h>`.
- Uses the filesystem for `temp.gz`.

## Integration Points
- Demonstrates both binary record-style usage and formatted-text usage of `ozstream`.
- Acts as a practical compatibility sample for `zstringlen` encoding/decoding.

## Risks
- Declares `void main()`, which is non-standard C++.
- Uses raw `new[]`/`delete[]` and temporary files, so it is a minimal sample rather than a robust automated test.
- Reopening `temp.gz` overwrites the previous binary content, so the sample is sequential rather than multi-phase persistent validation.

## Test/Build Signals
- Successful compilation and round-trip output of the three strings are the primary correctness signals.
- The second phase validates that formatted output can be sent through the gzip wrapper without crashing.
