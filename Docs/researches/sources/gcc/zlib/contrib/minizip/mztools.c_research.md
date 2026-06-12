# Research: sources/gcc/zlib/contrib/minizip/mztools.c

## Purpose
- This file implements `unzRepair`, a recovery helper that reconstructs a central directory for damaged ZIP files by scanning local file headers.
- It is an auxiliary tool layer rather than part of the normal unzip stream path.

## Important APIs/Data Structures
- The only exported API is `unzRepair(const char* file, const char* fileOut, const char* fileOutTmp, uLong* nRecovered, uLong* bytesRecovered)`.
- The helper macros `READ_8`, `READ_16`, `READ_32`, `WRITE_8`, `WRITE_16`, and `WRITE_32` encode the little-endian ZIP header parsing and reconstruction logic.

## Control Flow
- The function opens the damaged input, a repaired output, and a temporary central-directory file, then loops over local-file headers while the signature `0x04034b50` continues to appear.
- For each entry it copies the local header, filename, extra field, and compressed data to the output, while also synthesizing a corresponding central-directory header into the temporary file.
- After the scan ends it writes a minimal end-of-central-directory record, appends the temporary central directory to the output archive, removes the temporary file, and returns recovered-entry counts.

## Dependencies
- The implementation depends only on stdio, libc memory/string helpers, zlib status codes, and the public `unzip.h` header for exported declarations.
- It does not rely on the main `unzip.c` parser, which is why it reimplements ZIP header encoding manually.

## Integration Points
- This utility is exposed through `mztools.h` and can be linked by applications that need a last-resort repair path separate from normal archive reading.
- Its output format is meant to produce a new archive that the ordinary MiniZip unzip logic can then open and traverse.

## Risks
- The implementation is simplistic: it uses fixed-size filename and extra-field buffers and reads each entry's compressed payload into a single allocated block, which can fail badly on large or malicious entries.
- It synthesizes only classic end-of-central-directory structures, so Zip64-heavy or more exotic archive features are not fully represented here.

## Test/Build Signals
- The function reports `nRecovered` and `bytesRecovered`, which are the main runtime success signals for callers.
- There is no dedicated test in the listed files; validation would require damaged-archive fixtures and successful reopening of the reconstructed output through `unzip.c`.
