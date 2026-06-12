# Research: sources/llvm-project/lldb/source/Plugins/SyntheticFrameProvider/ScriptedFrameProvider/ScriptedFrameProvider.cpp

## Purpose
Implements a synthetic frame provider backed by LLDB's scripting interface. It lets script-defined providers reorder existing frames, create frames from dictionaries, or return scripted frame objects.

## Important APIs/data structures
`ScriptedFrameProvider` registers under `ScriptedFrameProvider`. `CreateInstance` validates input frames and scripted metadata, obtains a `ScriptInterpreter`, creates a `ScriptedFrameProviderInterface`, creates the script plugin object, and returns a provider. `GetFrameAtIndex` handles unsigned integers, dictionaries with `pc`, and generic scripted objects.

## Control flow
Creation exits with errors for invalid input, missing script interpreter/interface, invalid metadata, or invalid script object; it returns null when the descriptor or script says it does not apply to the thread. Frame retrieval asks the script interface for an object. Integer responses borrow or pass through real frames, dictionaries synthesize a `StackFrame` at a PC-derived symbol context, and generic objects create `ScriptedFrame` instances.

## Dependencies
Depends on LLDB plugin manager, scripted process/frame classes, debugger/script interpreter interfaces, target stack-frame/thread/process APIs, borrowed stack frames, structured data, scripted metadata, status, and LLVM errors.

## Integration points
Registers as a synthetic frame provider plugin and cooperates with the selected script interpreter. It integrates with stack frame lists and preserves real frames through `BorrowedStackFrame` when scripts remap frame indexes.

## Risks
Script return types are runtime-validated and produce errors if malformed. Dictionary frames require a `pc` key and do not currently model CFA validity or artificial/zeroth-frame behavior. The provider stores a reference to the descriptor, so descriptor lifetime must exceed provider use.

## Test/build signals
Tests should cover invalid metadata, non-applicable threads, missing script interpreter, script object creation failure, integer frame borrowing, dictionary PC frame creation, scripted object frames, and error messages for invalid return types.
