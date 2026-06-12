# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-delayed.cpp

## Purpose
This negative test checks that `modernize-use-equals-default` does not warn under delayed template parsing for the provided dependent template case.

## Important APIs/Data Structures
The file contains a template `S<Ty>` with an empty constructor. The dependent context is the whole test fixture.

## Control Flow
The `RUN` line invokes `clang-tidy` directly with `-fdelayed-template-parsing` and pipes output to `count 0`, requiring zero diagnostics.

## Dependencies
It depends on the clang-tidy binary, the `count` test utility, and Clang delayed-template-parsing behavior.

## Integration Points
It probes the check's interaction with delayed template parsing, especially on Windows/MSVC-like parsing modes.

## Risks
The guarded risk is a spurious diagnostic or crash caused by analyzing a not-yet-instantiated or delayed template body.

## Test/Build Signals
The only pass signal is no output from clang-tidy for this file.
