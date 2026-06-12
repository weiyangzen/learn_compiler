# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/PythonReadline.h

## Purpose

`PythonReadline.h` conditionally enables LLDB's libedit-backed Python readline compatibility module. It exists to avoid GNU readline and libedit symbol collisions in Linux builds where LLDB uses libedit.

## Important APIs/data structures

- `LLDB_USE_LIBEDIT_READLINE_COMPAT_MODULE` is defined when `LLDB_ENABLE_LIBEDIT` and `__linux__` are both true.
- `initlldb_readline()` is declared as a `PyMODINIT_FUNC` module initializer for the compatibility readline module.

## Control flow

The header first includes `lldb/Host/Config.h` to read build feature macros. In the supported configuration, it includes `Python.h` before standard headers as required by Python's C API guidance, defines the compatibility macro, and declares the initializer. Otherwise it exposes no module declaration, leaving `PythonReadline.cpp` as a null implementation.

## Dependencies

- LLDB host config macros control whether the module exists.
- Python C API is included only in the enabled configuration.
- `PythonReadline.cpp` supplies the implementation behind the declaration.

## Integration points

- `ScriptInterpreterPython.cpp` checks `LLDB_USE_LIBEDIT_READLINE_COMPAT_MODULE` and registers `initlldb_readline` with `PyImport_AppendInittab("readline", ...)`.
- The macro also controls whether `PythonReadline.cpp` includes libedit and installs `PyOS_ReadlineFunctionPointer`.

## Risks

- Include order matters. The file documents that Python may alter preprocessor definitions affecting standard headers, so `Python.h` must come first in the guarded branch.
- This header only supports the libedit workaround on Linux. Other platforms rely on their own readline behavior.
- If the macro is enabled without matching libedit linkage, the implementation will fail to build or link.

## Test/build signals

- Linux libedit builds should compile `initlldb_readline()` and avoid GNU readline linkage conflicts.
- Non-Linux or non-libedit builds should not expose the macro or initializer.
- Python startup tests can confirm that the built-in `readline` initializer is only registered for the guarded configuration.
