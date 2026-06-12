# Research: sources/llvm-project/lld/test/COFF/thunk-replace.s

## Purpose
Regression test for diagnostic handling when an import thunk such as `MessageBoxA` is replaced during linking.

## Important APIs/Data Structures
`llvm-mc`, `llvm-ar`, `lld-link`, import libraries, `-opt:noref`, `FileCheck`, and `LLD_IN_TEST=1` deterministic diagnostics.

## Control Flow
The test builds a main object, another object archived into a library, and links against a fixture import library plus that archive. The link is expected to fail and report that `MessageBoxA` was replaced.

## Dependencies
Depends on x86_64 COFF import thunk resolution, archive loading, and replacement diagnostics.

## Integration Points
Covers symbol replacement behavior across import libraries and ordinary archive members during COFF resolution.

## Risks
If thunk replacement diagnostics are lost, users can see confusing downstream failures instead of the relevant replaced-symbol message.

## Test/Build Signals
FileCheck expects the output text `MessageBoxA was replaced`.
