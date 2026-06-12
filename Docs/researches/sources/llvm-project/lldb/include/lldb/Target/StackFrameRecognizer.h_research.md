# Research: sources/llvm-project/lldb/include/lldb/Target/StackFrameRecognizer.h

## Purpose
`StackFrameRecognizer.h` defines the extension points and registry for recognizing special stack frames. Recognizers can attach custom arguments, exception objects, stop descriptions, most-relevant-frame hints, and hide-frame behavior to matched frames. The header also defines a scripted recognizer and a value-object wrapper for recognized synthesized values.

## Important APIs/Data Structures
`RecognizedStackFrame` stores recognized arguments and stop description, with virtual APIs for arguments, exception object, most relevant frame, stop description, and hide decision.

`StackFrameRecognizer` is the base recognizer interface with `RecognizeFrame(StackFrameSP)` and `GetName`.

`ScriptedStackFrameRecognizer` stores a script interpreter, script object, and Python class name, and overrides recognition/name APIs.

`StackFrameRecognizerManager` stores a deque of `RegisteredEntry` records. Entries include ID, recognizer, regex flag, module name or regex, symbol list or regex, mangling preference, first-instruction-only flag, and enabled flag. Manager APIs add recognizers by exact symbols or regex, iterate entries, enable/disable/remove recognizers, remove all, find a recognizer for a frame, recognize a frame, and expose a generation counter.

`ValueObjectRecognizerSynthesizedValue` wraps an existing `ValueObject` while presenting a different `ValueType`.

## Control Flow
Recognizers are registered with module and symbol filters. During frame recognition, the manager compares a frame's module/symbol against enabled entries, honors mangled/demangled preferences and first-instruction-only constraints, then calls the matching recognizer. Scripted recognizers delegate to Python/script interpreter objects.

The manager bumps a generation counter whenever recognizer registrations change; `StackFrame` can use this to invalidate cached recognition data.

## Dependencies
The header depends on `VariableList`, `StopInfo`, `StructuredData`, `ValueObject`, `ValueObjectList`, LLDB private/public forwards, regex pointers, mangled name preferences, and STL deque/vector/optional/cstdint.

## Integration Points
`StackFrame::GetRecognizedFrame` and `StackFrame::IsHidden` consume recognized-frame data. `StackFrameList::SelectMostRelevantFrame` can use recognizers and stop info to choose a better selected frame. Scripted recognizers integrate with the script interpreter. Commands and APIs that show frame variables or exception information can display recognized arguments and synthesized values.

## Risks
Recognizers can call user script and arbitrary code during stack display or selected-frame selection. Matching by symbol names and mangling preferences can miss frames or match too broadly. The first-instruction-only option relies on accurate frame PC and symbol bounds. Generation counter is 16-bit, so very high churn can wrap and potentially hide cache invalidations.

## Test/Build Signals
Tests should cover exact and regex registration, module and symbol matching, mangled versus demangled preferences, enable/disable/remove/all-remove behavior, generation changes, scripted recognizer success/failure, recognized arguments and exception objects, hidden frame behavior, most-relevant-frame selection, and synthesized value-object type/value forwarding.
