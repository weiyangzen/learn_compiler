# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ConfusableTable/BuildConfusableTable.cpp

## Purpose
Implements the host tool that converts Unicode confusables data into a C++ include file consumed by `ConfusableIdentifierCheck`.

## Important APIs/Data Structures
Important APIs are `MemoryBuffer::getFile`, `SplitString`, UTF32 vectors, sorting, `raw_fd_ostream`, and the generated `ConfusableEntries` array shape containing `codepoint` plus fixed-size `values` arrays.

## Control Flow
`main` opens the input file from `argv[1]`, drops content before the first `#`, splits into lines, skips comment lines, parses semicolon-separated source and target code points as hex UTF32 values, appends a zero sentinel to each target sequence, sorts entries by source code point, computes the largest target sequence length, and writes a C++ array declaration to `argv[2]`.

## Dependencies
Depends on LLVM ADT utilities, string extras, UTF conversion types, memory buffers, and raw streams.

## Integration Points
Built as `clang-tidy-confusable-chars-gen` by the `ConfusableTable` CMake file and invoked by the misc module CMake custom command to generate `Confusables.inc`.

## Risks
The tool assumes valid command-line arguments and well-formed input; missing arguments are not checked before indexing `argv`. It treats parse failures for malformed lines as exit code 2, but integer conversion failures are not explicitly validated.

## Test/Build Signals
Build signal is successful host executable compilation and successful generation of `Confusables.inc`. Tests or build validation should cover malformed input, comments, multi-codepoint mappings, sorting, and sentinel generation.
