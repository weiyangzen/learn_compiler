# Research: sources/llvm-project/lldb/source/Target/StackFrameRecognizer.cpp

## Purpose
`StackFrameRecognizer.cpp` implements LLDB's stack-frame recognizer registry and the scripted recognizer bridge. Recognizers match frames by module and symbol filters, synthesize recognized argument values, optionally hide frames, and help stack presentation select more meaningful frames.

## Important APIs and Data Structures
- `ScriptedRecognizedStackFrame` is a file-local `RecognizedStackFrame` implementation that stores synthesized arguments and a hide flag.
- `ScriptedStackFrameRecognizer` owns a `ScriptInterpreter` pointer, a Python class name, and a script object created by `CreateFrameRecognizer`.
- `StackFrameRecognizerManager` owns `RegisteredEntry` records in `m_recognizers`; entries contain recognizer id, enabled state, recognizer object, exact or regexp module/symbol filters, mangling preference, and `first_instruction_only`.
- Manager APIs include `AddRecognizer`, `ForEach`, `SetEnabledForID`, `RemoveRecognizerWithID`, `RemoveAllRecognizers`, `GetRecognizerForFrame`, `RecognizeFrame`, and generation tracking via `BumpGeneration`.

## Control Flow
Scripted recognizer construction asks the script interpreter to instantiate the configured recognizer class. `RecognizeFrame` exits if either the interpreter or script object is unavailable, fetches recognized arguments from the interpreter, wraps each argument in `ValueObjectRecognizerSynthesizedValue`, asks the interpreter whether the frame should be hidden, and returns a `ScriptedRecognizedStackFrame`.

Recognizer registration pushes new entries to the front of the list so newer recognizers have priority. Exact registrations use a module `ConstString` plus symbol array; regexp registrations use regular-expression objects. Each registry mutation increments a 16-bit generation counter.

`GetRecognizerForFrame` builds a symbol context from the candidate frame, requires a module and symbol, derives the module filename and requested function/symbol name, then walks enabled recognizers in priority order. It applies exact module filters, module regexps, exact symbol arrays, symbol regexps, and the optional first-instruction-only check before returning the first matching recognizer. `RecognizeFrame` then calls that recognizer.

## Dependencies
The file depends on `StackFrame`, `Module`, `Symbol`, `Mangled::NamePreference`, `ScriptInterpreter`, `ValueObjectList`, `ValueObjectRecognizerSynthesizedValue`, `RegularExpression`, LLVM collection helpers, and shared pointer aliases from LLDB.

## Integration Points
`StackFrame` can ask its target's recognizer manager for a recognized frame, and `StackFrameList::SelectMostRelevantFrame` uses recognized-frame metadata to pick a better frame for user focus. Command-layer recognizer management can enumerate entries through `ForEach`, toggle or remove entries by id, and observe generation changes to invalidate cached recognition.

## Risks
Matching is first-hit wins and newer recognizers are inserted first, so registration order affects behavior. Exact module matching uses only the module filename, not a full path. Regex entries are reported through `ForEach` by wrapping the symbol regex text as a single `ConstString`, which is useful for display but not equivalent to exact symbols.

Scripted recognition can run user code and may return stale or invalid value objects; callers must continue to tolerate null recognizers and empty argument lists. The generation counter wraps at 16 bits, so consumers should treat it as a cache invalidation hint rather than a globally unique epoch.

## Test/Build Signals
Build signals include availability of the scripting interpreter interfaces and recognizer-related value-object classes. Runtime tests should cover exact and regexp recognizer registration, enable/disable/remove/list behavior, priority ordering, mangled-name preferences, first-instruction-only filtering, hidden frame presentation, synthesized recognized arguments, and failure cases where the script object cannot be created.
