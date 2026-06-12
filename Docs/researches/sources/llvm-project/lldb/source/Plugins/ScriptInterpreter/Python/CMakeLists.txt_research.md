# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/CMakeLists.txt

## Purpose
Defines Python script interpreter plugin sources, compile definitions, dynamic/static variants, and Python/linker configuration.

## Important APIs and Data Structures
Sets `LLDB_PYTHON_RELATIVE_LIBDIR` and `LLDB_PYTHON_EXE_RELATIVE_PATH` definitions, optionally adds libedit, lists core Python and interface sources, handles Windows Python SABI library directories, and creates either shared dynamic plugin plus static test target or a normal plugin target.

## Control Flow
Configuration first validates required Python relative paths, gathers source files including all `Interfaces/*.cpp` in this work item, then branches on `LLDB_ENABLE_DYNAMIC_SCRIPTINTERPRETERS`. Dynamic builds link the runtime plugin to `liblldb` and create `lldbStaticScriptInterpreterPython` for tests; non-dynamic builds link directly to LLDB component libraries.

## Dependencies
Depends on Python3 libraries/includes, optional LibEdit, LLDB component libraries, CMake wrapper helpers, and Apple module visibility handling.

## Integration Points
Integrates Python scripting and all Python scripted-interface adapters into LLDB's build and plugin loading model.

## Risks
Source-list drift can omit an interface implementation from the plugin. Dynamic mode depends on `liblldb` re-exporting private symbols and on matching LLVM RTTI addresses for errors. Required relative path variables are fatal at configure time.

## Test/Build Signals
Build signals include successful configuration with Python paths, plugin/shared library creation, wrapper generation, static test library creation in dynamic mode, and include/link directories for Python.
