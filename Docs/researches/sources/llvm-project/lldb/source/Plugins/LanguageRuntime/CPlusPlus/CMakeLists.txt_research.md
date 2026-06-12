# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/CMakeLists.txt

## Purpose
Defines the C++ language runtime plugin target for LLDB.

## Important APIs and Data Structures
The target is `lldbPluginCPPRuntime` and compiles `CommandObjectCPlusPlus.cpp`, `CPPLanguageRuntime.cpp`, `ItaniumABIRuntime.cpp`, and `VerboseTrapFrameRecognizer.cpp`. It links LLDB breakpoint, core, interpreter, Clang type-system plugin, symbol, target, and value-object libraries, and links the Clang `CodeGen` library.

## Control flow
During configuration, this CMake file builds the runtime plugin that registers the C++ language runtime and the `language cplusplus` command subtree. `VerboseTrapFrameRecognizer.cpp` requires Clang CodeGen symbols for verbose trap reason demangling.

## Dependencies
The declared dependencies match runtime responsibilities: breakpoints, command interpreter, type systems, symbols, targets, values, and Clang code-generation support.

## Integration points
The build target provides the plugin object used by `CPPLanguageRuntime::Initialize`. It packages the Itanium ABI helper and stack-frame recognizers into the same runtime plugin.

## Risks
Missing `clangCodeGen` would break verbose trap recognizer linkage. Runtime implementation changes that use new LLDB subsystems require updating `LINK_LIBS`.

## Test/Build Signals
Successful build of `lldbPluginCPPRuntime` is the core signal. Runtime tests should cover C++ exception breakpoints, dynamic type lookup, `std::function` stepping, command registration, and verbose trap frame recognition.
