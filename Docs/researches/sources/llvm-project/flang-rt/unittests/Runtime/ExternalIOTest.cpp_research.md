# Research: sources/llvm-project/flang-rt/unittests/Runtime/ExternalIOTest.cpp

## Purpose
Comprehensive GoogleTest coverage for flang runtime external I/O APIs across direct/sequential, formatted/unformatted, fixed/variable records, nonadvancing input, endfile handling, encodings, unit numbers, and open status behavior.

## Important APIs/data structures
Defines `ExternalIOTests` using `CrashHandlerFixture`. It uses runtime I/O API cookies from `flang/Runtime/io-api.h`, descriptor helpers, runtime main/stop/extensions APIs, and C file functions to create or inspect external files.

## Control flow
Each test opens or prepares a unit/file, performs a sequence of runtime I/O calls, ends statements, and validates file bytes or read values. Coverage includes direct unformatted records with optional endian swapping, sequential fixed and variable unformatted records, direct and sequential formatted I/O, nonadvancing reads followed by writes, writing after endfile, UTF-8 and UCS external encodings, large unit numbers, append mode, and opening `STATUS=NEW` over an existing file.

## Dependencies
Depends on `CrashHandlerFixture`, GoogleTest, runtime descriptors, extensions, I/O API, main initialization, stop handling, and C stdio/string utilities.

## Integration points
Included in `RuntimeTests`; this is a primary integration test for `ExternalFileUnit`, connection state, record management, encoding conversion, and public I/O entry points.

## Risks
External I/O tests are sensitive to filesystem behavior, temporary filenames, byte order, newline/record conventions, and exact runtime error handling. A typo in test names such as `NonAvancing` is only naming, not behavior.

## Test/build signals
Passes when runtime-created files and records match expected bytes/text and I/O API status transitions complete without unexpected crashes.
