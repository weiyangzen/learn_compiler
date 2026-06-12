# Research: sources/llvm-project/clang-tools-extra/test/pp-trace/pp-trace-include.cpp

## Purpose
This file supports pp-trace testing for include callback tracing. pp-trace records Clang preprocessor callbacks as structured text, and this source or fixture constrains which callbacks should appear.

## Important APIs/Data Structures
- lit `RUN` pipeline with 1 command step(s) invoking `pp-trace` and usually piping to `FileCheck`.
- FileCheck assertions cover callback records such as EndOfMainFile, FileChanged, InclusionDirective, MacroDefined.
- Include edges: "Inputs/Level1A.h", "Inputs/Level1B.h".

## Control Flow
- lit invokes `pp-trace` with callback filters and compiler arguments, then FileCheck validates the emitted YAML-like event stream.
- Include directives create file-enter/exit and inclusion callback events.

## Dependencies
- The built `pp-trace` tool, Clang preprocessor callback APIs, LLVM lit, and FileCheck.
- Local pp-trace fixtures: "Inputs/Level1A.h", "Inputs/Level1B.h".

## Integration Points
- Belongs to pp-trace tests under `sources/llvm-project/clang-tools-extra/test/pp-trace`.
- Directly verifies pp-trace command-line behavior and callback serialization.
- Expected output is matched as a YAML-like sequence of callback dictionaries, tying this test to pp-trace formatting decisions.

## Risks
- Callback order and spelling are tied to Clang preprocessor implementation details and pp-trace formatting.
- Line/column path expectations can be platform-sensitive if path normalization changes.

## Test/Build Signals
- Source size: 149 line(s). Directive counts: CHECK=8, CHECK-NEXT=136, RUN=1.
- Representative `RUN` command: `pp-trace %s -- -undef -target x86_64 -std=c++11 | FileCheck --strict-whitespace %s`.
- Contains 144 FileCheck assertion line(s) for pp-trace output.
