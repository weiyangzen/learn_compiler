# Research: sources/llvm-project/lldb/include/lldb/Target/AssertFrameRecognizer.h

## Purpose
`AssertFrameRecognizer.h` declares stack-frame recognition support for assertion failures. It lets LLDB identify an abort/assert stop and surface the most relevant user frame rather than only the runtime abort frame.

## Important APIs/Data Structures
`RegisterAssertFrameRecognizer(Process *process)` installs the recognizer for a process. `AssertRecognizedStackFrame` derives from `RecognizedStackFrame` and stores the selected `lldb::StackFrameSP` returned by `GetMostRelevantFrame`. `AssertFrameRecognizer` derives from `StackFrameRecognizer`, names itself `"Assert StackFrame Recognizer"`, and overrides `RecognizeFrame`.

## Control Flow
Registration is process-driven. When a thread stops, frame recognizer infrastructure can invoke `RecognizeFrame` on the top frame. If the stop appears to be an abort/assert pattern for the platform, the recognizer searches upper frames and returns an `AssertRecognizedStackFrame` pointing at the more useful frame.

## Dependencies
The header includes `Process`, `StackFrameRecognizer`, `ConstString`, `FileSpec`, and `<tuple>`. It relies on shared pointer types from LLDB forward declarations through those includes.

## Integration Points
This integrates with process setup, stack-frame recognizer dispatch, stop presentation, and UI paths that query `RecognizedStackFrame::GetMostRelevantFrame`.

## Risks
Recognizer correctness depends on platform-specific abort/assert frame patterns. False positives could hide the actual stop frame; false negatives leave users on runtime frames. The header promises process/platform awareness but implementation must be careful about missing symbols and stripped runtimes.

## Test/Build Signals
Build signals come from recognizer subclasses matching the `StackFrameRecognizer` interface. Tests should cover assertion stops on supported platforms, stripped or partially symbolicated abort stacks, and cases where no assert frame exists above the abort frame.
