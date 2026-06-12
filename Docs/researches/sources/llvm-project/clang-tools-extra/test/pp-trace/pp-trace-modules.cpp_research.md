# Research: sources/llvm-project/clang-tools-extra/test/pp-trace/pp-trace-modules.cpp

## Purpose
This file supports pp-trace testing for module-related preprocessor callback tracing. pp-trace records Clang preprocessor callbacks as structured text, and this source or fixture constrains which callbacks should appear.

## Important APIs/Data Structures
- lit `RUN` pipeline with 2 command step(s) invoking `pp-trace` and usually piping to `FileCheck`.
- FileCheck assertions cover callback records such as EndOfMainFile, moduleImport.

## Control Flow
- lit invokes `pp-trace` with callback filters and compiler arguments, then FileCheck validates the emitted YAML-like event stream.

## Dependencies
- The built `pp-trace` tool, Clang preprocessor callback APIs, LLVM lit, and FileCheck.
- Clang module support and any test module-map fixtures referenced by the command line.

## Integration Points
- Belongs to pp-trace tests under `sources/llvm-project/clang-tools-extra/test/pp-trace`.
- Directly verifies pp-trace command-line behavior and callback serialization.
- Expected output is matched as a YAML-like sequence of callback dictionaries, tying this test to pp-trace formatting decisions.

## Risks
- Callback order and spelling are tied to Clang preprocessor implementation details and pp-trace formatting.
- Line/column path expectations can be platform-sensitive if path normalization changes.

## Test/Build Signals
- Source size: 20 line(s). Directive counts: CHECK=1, CHECK-NEXT=10, RUN=2.
- Representative `RUN` command: `rm -rf %t`.
- Contains 11 FileCheck assertion line(s) for pp-trace output.
