# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/VerboseTrapFrameRecognizer.h

## Purpose
Declares the stack-frame recognizer types for Clang verbose trap diagnostics.

## Important APIs and Data Structures
The header declares `RegisterVerboseTrapFrameRecognizer(Process &)`, `VerboseTrapRecognizedStackFrame`, and `VerboseTrapFrameRecognizer`. `VerboseTrapRecognizedStackFrame` stores a most-relevant frame and overrides `GetMostRelevantFrame`; `VerboseTrapFrameRecognizer` names itself and overrides `RecognizeFrame`.

## Control flow
The C++ runtime calls the registration function for each process. Once registered, LLDB calls `RecognizeFrame` on matching trap frames and receives a recognized frame object that redirects presentation to the user-relevant frame.

## Dependencies
The header depends on `lldb/Target/StackFrameRecognizer.h` and forward declarations/types reachable through LLDB headers, including `Process`, `StackFrameSP`, and `RecognizedStackFrameSP`.

## Integration points
The recognizer is part of the C++ runtime plugin and participates in LLDB's target frame recognizer manager.

## Risks
The header's comments mention parent-frame selection and diagnostic stop reason behavior; implementation must keep that contract aligned with Clang's emitted debug-info convention.

## Test/Build Signals
Build coverage is through the C++ runtime plugin. Tests should verify that registered recognizers produce a recognized frame with the expected stop description and most relevant frame.
