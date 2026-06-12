# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/multiple-providers.cpp

## Purpose
Ensures include-cleaner preserves multiple included headers that can provide the same referenced symbol.

## Important APIs/data structures
Includes `foo.h` and `foo2.h`, references `foo()`, and checks `--print=changes` output with `CHECK-NOT` lines.

## Control flow
The test runs the tool with the fixture include path and verifies neither provider header is reported for removal.

## Dependencies
Depends on `Inputs/foo.h`, `Inputs/foo2.h`, `clang-include-cleaner`, and `FileCheck`.

## Integration points
Exercises provider matching and used-include marking when several includes satisfy one symbol.

## Risks
Provider ranking or deduplication changes might incorrectly mark one provider unused.

## Test/build signals
No `- "foo.h"` or `- "foo2.h"` lines in tool output is the signal.
