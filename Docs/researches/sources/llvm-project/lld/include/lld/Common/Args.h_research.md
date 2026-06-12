# Research: sources/llvm-project/lld/include/lld/Common/Args.h

## Purpose
Declares shared helpers for extracting and normalizing linker command-line arguments.

## Important APIs/Data Structures
`args::getCGOptLevel`, `getInteger`, `getHex`, `getStrings`, `getZOptionValue`, `getLines`, and `getFilenameWithoutExe` operate on LLVM `InputArgList`, `MemoryBufferRef`, and `StringRef`.

## Control Flow
Drivers call these helpers after option parsing to convert strings into typed values, collect repeated arguments, parse `-z` style key/value options, split response/list files into lines, and normalize executable names.

## Dependencies
Depends on `lld/Common/LLVM.h`, LLVM codegen enums, memory buffers, and option parser declarations.

## Integration Points
Shared across LLD frontends that need consistent command-line conversion behavior.

## Risks
Bad defaulting or numeric parsing can silently change linker semantics. Line splitting and filename normalization must stay platform-aware through implementations.

## Test/Build Signals
Compilation catches declaration mismatches; driver lit tests for numeric options, list files, and executable name handling validate behavior.
