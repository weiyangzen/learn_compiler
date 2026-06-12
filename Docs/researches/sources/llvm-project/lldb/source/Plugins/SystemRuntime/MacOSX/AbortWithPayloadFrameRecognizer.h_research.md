# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AbortWithPayloadFrameRecognizer.h

## Purpose
Declares the Darwin abort-with-payload frame recognizer and its recognized-frame wrapper.

## Important APIs/data structures
Declares `RegisterAbortWithPayloadFrameRecognizer(Process *)`, `AbortWithPayloadRecognizedStackFrame`, and `AbortWithPayloadFrameRecognizer`. The recognizer overrides `GetName` and `RecognizeFrame`.

## Control flow
Clients call the registration function for a process; LLDB's frame recognizer manager invokes `RecognizeFrame` on matching stack frames.

## Dependencies
Includes `Process`, `StackFrameRecognizer`, `ConstString`, `FileSpec`, and tuple. Implementation adds ABI, value object, structured data, and type-system dependencies.

## Integration points
Used by MacOSX system-runtime initialization to annotate `__abort_with_payload` frames with synthetic arguments and crash metadata.

## Risks
The recognized frame constructor accepts frame and argument shared pointers by non-const reference, though it only needs the argument list in the implementation. The recognizer is specific to Darwin abort APIs.

## Test/build signals
Header compilation validates recognizer override signatures. Tests should assert recognizer name and that registration targets the expected module/symbol pair.
