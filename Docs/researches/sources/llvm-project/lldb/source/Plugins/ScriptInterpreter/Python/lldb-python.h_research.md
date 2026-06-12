# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/lldb-python.h

## Purpose

`lldb-python.h` is the local Python C API include wrapper for LLDB's Python script interpreter plugin. It normalizes platform-specific preprocessor state, configures optional Python limited API support, includes `Python.h`, and enforces LLDB's minimum supported Python version.

## Important APIs/data structures

- `LLDB_MINIMUM_PYTHON_VERSION` is set to Python 3.8.
- `Py_LIMITED_API` is defined to the minimum version when `LLDB_ENABLE_PYTHON_LIMITED_API` is enabled.
- A static assertion rejects Python headers older than the minimum version.
- `PyBUF_READ` is defined if missing because Python's stable ABI exposes `PyMemoryView_FromMemory` without all buffer flag constants.
- `g_fcxx_modules_workaround` is a temporary clang module build workaround involving `llvm::Expected<bool>`.

## Control flow

The header first includes LLVM error support for the module workaround. On Linux it undefines `_POSIX_C_SOURCE` and `_XOPEN_SOURCE` before including Python because Python may define conflicting values. On Apple it includes `<locale>` before `Python.h` to avoid `_PY_PORT_CTYPE_UTF8_ISSUE` macro redefinitions.

If limited API mode is requested, the header defines `Py_LIMITED_API` before including `Python.h`. After inclusion, it asserts the Python version and supplies `PyBUF_READ` when needed.

## Dependencies

- LLVM `Error.h` for the temporary clang module workaround.
- LLVM compiler support headers.
- Platform macros from the build configuration determine Linux, Apple, and limited API behavior.
- Python development headers are required.

## Integration points

- All local Python plugin files include this wrapper rather than including `Python.h` directly, except `PythonReadline.h` in its guarded branch.
- `PythonDataObjects`, `SWIGPythonBridge`, and `ScriptInterpreterPython` depend on the API configuration established here.
- Limited API builds use this header to keep the plugin ABI-compatible with Python releases from 3.8 onward.

## Risks

- Include order is critical. Defining `Py_LIMITED_API` or undefining feature macros after `Python.h` would be too late.
- The clang modules workaround is intentionally temporary and can become stale.
- `PyBUF_READ` fallback must stay consistent with CPython's ABI expectations.
- Raising the minimum Python version affects every consumer of LLDB's Python plugin.

## Test/build signals

- Builds with Python older than 3.8 fail at the static assertion.
- Limited API builds should compile without non-stable Python API use leaking through this include.
- Linux builds should avoid `_POSIX_C_SOURCE` and `_XOPEN_SOURCE` redefinition warnings from Python headers.
- Apple builds should avoid locale-related macro redefinition issues.
