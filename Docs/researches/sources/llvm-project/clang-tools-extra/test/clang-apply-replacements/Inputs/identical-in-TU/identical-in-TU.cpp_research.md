# Research: sources/llvm-project/clang-tools-extra/test/clang-apply-replacements/Inputs/identical-in-TU/identical-in-TU.cpp

## Purpose
Provides a target for duplicate replacements within the same translation unit; the expected result contains two inserted zero characters.

## Important APIs/Data Structures
Small C++ declarations and statements plus `// CHECK:` comments that encode the expected post-replacement output.

## Control Flow
The driver test copies or filters this file into a temporary directory, applies YAML/YML replacements, then FileCheck or diff validates the resulting text.

## Dependencies
Depends on paired replacement files in the same Inputs directory and the clang-apply-replacements driver test.

## Integration Points
Acts as the target source file for replacement application tests.

## Risks
Every offset in the paired YAML depends on this file byte-for-byte; CRLF fixtures additionally depend on newline preservation.

## Test/Build Signals
Pass signal is FileCheck/diff matching the expected transformed source after replacement application.
