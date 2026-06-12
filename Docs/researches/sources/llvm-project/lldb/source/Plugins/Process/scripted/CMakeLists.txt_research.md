# Research: sources/llvm-project/lldb/source/Plugins/Process/scripted/CMakeLists.txt

## Purpose
Defines the LLDB `lldbPluginScriptedProcess` target and its scripted process/thread/frame sources.

## Important APIs/data structures
- Source files: `ScriptedProcess.cpp`, `ScriptedThread.cpp`, and `ScriptedFrame.cpp`.
- Links LLVM BinaryFormat, Object, and Support components.
- Links LLDB Core, Target, Utility, and ProcessUtility libraries.

## Control flow
CMake builds the scripted process plugin as an LLDB plugin target. `ScriptedFrame.cpp` relies on ProcessUtility for `RegisterContextMemory`, matching the link dependency.

## Dependencies
Depends on `add_lldb_library` and the listed LLVM/LLDB libraries. The target groups scripted process, thread, and frame implementations into one plugin.

## Integration points
Produces the scripted process plugin that integrates with LLDB's scripting interfaces and synthetic frame/register support.

## Risks
Omitting ProcessUtility would break `ScriptedFrame`'s register-memory context dependency. Adding new scripted source files requires updating this build target.

## Test/build signals
A successful build of `lldbPluginScriptedProcess` validates target wiring. Runtime scripted process/frame tests validate that the plugin loads and constructs scripted frames.
