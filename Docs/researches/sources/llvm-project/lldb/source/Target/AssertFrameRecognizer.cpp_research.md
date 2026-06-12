# Research: sources/llvm-project/lldb/source/Target/AssertFrameRecognizer.cpp

## Purpose
Registers and implements a stack-frame recognizer that identifies assertion-related stops and chooses the user frame most relevant to the assert.

## Important APIs/data structures
`SymbolLocation` is filled by `GetAbortLocation` and `GetAssertLocation` with platform-specific module names and symbols. `AssertFrameRecognizer::RecognizeFrame` returns `AssertRecognizedStackFrame`, which stores the selected frame and description.

## Control flow
Registration selects abort symbols for Darwin-family or Linux targets. Linux abort symbol matching is regex-based to handle aliases and symbol versions. Recognition fetches up to six frames, searches for the assert symbol/module, and returns the following caller frame or the last fetched frame.

## Dependencies
Uses `Process`, `Target`, `Thread`, `StackFrameList`, `SymbolContext`, `Module`, `SymbolLocation`, `RegularExpression`, and unwind logging.

## Integration points
Hooked into the target frame-recognizer manager during process setup. Stop presentation can use `GetMostRelevantFrame` and the `"hit program assert"` description.

## Risks
Only Darwin-family and Linux OS types are supported. Hard-coded module/symbol names can miss libc variants. The six-frame search bound may miss deep assert wrappers.

## Test/build signals
Signals include assert-stop tests on supported platforms, frame-recognizer registration tests, and stack display checks for selected relevant frames.
