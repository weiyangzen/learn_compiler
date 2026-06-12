# Research: sources/llvm-project/lldb/unittests/Target/PathMappingListTest.cpp

## Purpose
This unit test validates `PathMappingList` remapping and reverse-remapping behavior for relative paths, absolute POSIX paths, root mappings, and non-Windows cross-platform Windows-style paths.

## Important APIs/Data Structures
The local `Matches` struct stores original and expected remapped `FileSpec` values, with an overload for explicit `llvm::sys::path::Style`. `TestPathMappings` drives `PathMappingList::RemapPath` and `ReverseRemapPath`, comparing results through `FileSpec` normalization and `ConstString`.

## Control Flow
Each test builds a `PathMappingList`, appends one mapping, then passes expected successes and failures to `TestPathMappings`. The helper first verifies negative cases, then checks remap and reverse-remap symmetry for every expected match.

## Dependencies
The file depends on `lldb/Target/PathMappingList.h`, `lldb/Utility/FileSpec.h`, `llvm/ADT/ArrayRef.h`, and GoogleTest.

## Integration Points
The tests exercise source-path rewriting used by LLDB target settings and debug-info lookup paths, including path normalization across path syntaxes.

## Risks
Platform conditionals affect expected failures. Cross-platform Windows path cases are skipped on Windows, so behavior there is not covered by this test.

## Test/Build Signals
Failures indicate broken path prefix matching, normalization, root remapping, or reverse mapping. The test is part of the LLDB Target unit-test suite.
