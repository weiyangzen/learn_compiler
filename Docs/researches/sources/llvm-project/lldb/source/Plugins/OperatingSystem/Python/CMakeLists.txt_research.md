# Research: sources/llvm-project/lldb/source/Plugins/OperatingSystem/Python/CMakeLists.txt

## Purpose
This CMake file defines LLDB's Python-backed operating-system plugin target.

## Important APIs and Data Structures
The build API is `add_lldb_library(lldbPluginOperatingSystemPython PLUGIN ...)`. It compiles `OperatingSystemPython.cpp` and links LLDB `lldbCore`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbValueObject`, and `lldbPluginProcessUtility`.

## Control flow
When included by the parent `OperatingSystem` CMake file, this target is created and compiled. Runtime control flows through plugin registration in `OperatingSystemPython.cpp`, which is compiled conditionally by `LLDB_ENABLE_PYTHON` guards.

## Dependencies
The target needs interpreter support for scripting, process utility register contexts and thread-memory helpers, target/process APIs, symbol/value object APIs, and core plugin infrastructure.

## Integration points
The plugin target integrates scripted operating-system thread discovery into LLDB when Python is enabled. It lets process plugins delegate OS-specific thread/register modeling to Python classes.

## Risks
The parent directory controls inclusion, while the source also has `#if LLDB_ENABLE_PYTHON`; build settings must stay consistent. Removing `lldbInterpreter` or `lldbPluginProcessUtility` would break scripting or register-context creation.

## Test/Build Signals
Build signals are successful target creation when Python is enabled and absence when disabled. Runtime tests should load a Python OS plugin file and verify thread list and register context integration.
