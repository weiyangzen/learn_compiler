# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/MSVCRTCFrameRecognizer.cpp

## Purpose
`MSVCRTCFrameRecognizer.cpp` implements a stack-frame recognizer for MSVC run-time check failures. It turns stops inside the CRT `failwithmessage` helper into a human-readable stop description.

## Important APIs/data structures
- `RegisterMSVCRTCFrameRecognizer` registers `MSVCRTCFrameRecognizer` with the target's frame recognizer manager for functions named `failwithmessage`.
- `MSVCRTCFrameRecognizer::RecognizeFrame` inspects frame index, current Windows exception code, function name, local variables, and target memory.
- The recognizer reads the `msg` variable, treats it as a C string pointer, and returns `MSVCRTCRecognizedFrame` with `"Run-time check failure: "` plus the message.

## Control flow
Recognition only proceeds for frame zero and only when `ProcessWindows::GetActiveExceptionCode` reports `EXCEPTION_BREAKPOINT`. It then confirms the function name contains `failwithmessage`, searches in-scope variables for `msg`, reads its value as a pointer, and reads a C string from process memory.

## Dependencies
The file depends on `ProcessWindows`, `StackFrameRecognizer`, `Target`, `Thread`, `VariableList`, `ValueObject`, `ConstString`, and LLDB process memory reads.

## Integration points
This recognizer is registered per `ProcessWindows` target and improves stop descriptions for MSVC CRT runtime-check traps triggered via `__debugbreak`. It integrates with LLDB's generic frame recognizer manager.

## Risks
The implementation uses `static_cast<ProcessWindows *>` from the frame's process, so it must only run in the Windows process plugin context. It depends on debug info exposing a variable named `msg`; optimized or stripped CRT frames may not produce a message. The function-name test is substring based and could match unexpected names, though the registration also filters on `failwithmessage`.

## Test/build signals
Tests should compile an MSVC runtime-check failure with debug info and verify the stop description. Negative tests should cover non-breakpoint exceptions, non-zero frames, missing `msg`, null message pointers, and non-Windows process contexts.
