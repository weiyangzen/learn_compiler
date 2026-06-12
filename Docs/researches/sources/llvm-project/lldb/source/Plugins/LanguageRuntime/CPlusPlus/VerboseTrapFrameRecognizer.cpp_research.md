# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/VerboseTrapFrameRecognizer.cpp

## Purpose
Implements stack-frame recognition for Clang verbose traps so LLDB can present a meaningful stop description and most relevant user frame.

## Important APIs and Data Structures
The file implements `FindMostRelevantFrame`, `VerboseTrapRecognizedStackFrame`, `VerboseTrapFrameRecognizer::RecognizeFrame`, and `RegisterVerboseTrapFrameRecognizer`. It uses `clang::CodeGen::DemangleTrapReasonInDebugInfo` and `ClangTrapPrefix`.

## Control flow
Recognition only runs for frame zero. It walks parent frames up to a defensive limit, skipping functions whose names start with `std::`, and records the first non-`std::` frame as most relevant. It then inspects inline function debug info in frame zero, demangles the encoded trap reason, builds a stop description from category and message, and returns a `VerboseTrapRecognizedStackFrame`.

## Dependencies
The implementation depends on LLDB stack frame recognizer APIs, symbol context and inline block data, target/process frame recognizer registration, logging, and Clang CodeGen's verbose trap demangler.

## Integration points
`CPPLanguageRuntime` registers this recognizer during runtime construction. The recognizer is associated with symbols matching `ClangTrapPrefix` and uses demangled symbol preference.

## Risks
Recognition depends on compiler-emitted inline function debug info and Clang's trap reason encoding. The search for user frames treats all `std::` frames as library internals and may miss relevant user code inside namespace `std` or fail when stack depth exceeds 128 frames.

## Test/Build Signals
Tests should compile code that emits verbose traps, stop in LLDB, and verify the stop description and most relevant frame. Build coverage requires `clangCodeGen` linkage in the C++ runtime plugin.
