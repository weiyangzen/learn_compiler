# Research: sources/llvm-project/clang-tools-extra/test/pp-trace/pp-trace-pragma-ms.cpp

## Purpose
This file supports pp-trace testing for Microsoft pragma callback tracing. pp-trace records Clang preprocessor callbacks as structured text, and this source or fixture constrains which callbacks should appear.

## Important APIs/Data Structures
- lit `RUN` pipeline with 1 command step(s) invoking `pp-trace` and usually piping to `FileCheck`.
- FileCheck assertions cover callback records such as EndOfMainFile, PragmaComment, PragmaDetectMismatch, PragmaDirective, PragmaMessage, PragmaWarning, PragmaWarningPop, PragmaWarningPush.

## Control Flow
- lit invokes `pp-trace` with callback filters and compiler arguments, then FileCheck validates the emitted YAML-like event stream.
- Pragma lines exercise corresponding Clang preprocessor pragma callbacks.

## Dependencies
- The built `pp-trace` tool, Clang preprocessor callback APIs, LLVM lit, and FileCheck.

## Integration Points
- Belongs to pp-trace tests under `sources/llvm-project/clang-tools-extra/test/pp-trace`.
- Directly verifies pp-trace command-line behavior and callback serialization.
- Expected output is matched as a YAML-like sequence of callback dictionaries, tying this test to pp-trace formatting decisions.

## Risks
- Callback order and spelling are tied to Clang preprocessor implementation details and pp-trace formatting.
- Line/column path expectations can be platform-sensitive if path normalization changes.
- Pragma callback availability can depend on language mode or target options.

## Test/Build Signals
- Source size: 106 line(s). Directive counts: CHECK=1, CHECK-NEXT=87, RUN=1.
- Representative `RUN` command: `pp-trace -callbacks '*,-FileChanged,-MacroDefined' %s -- -target x86_64-unknown-windows-msvc -fms-extensions -w | FileCheck --strict-whitespace %s`.
- Contains 88 FileCheck assertion line(s) for pp-trace output.
