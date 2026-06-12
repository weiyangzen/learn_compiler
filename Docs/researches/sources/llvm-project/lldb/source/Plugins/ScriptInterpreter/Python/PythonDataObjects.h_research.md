# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/PythonDataObjects.h

## Purpose

`PythonDataObjects.h` declares LLDB's local C++ object model for Python values. It provides typed wrappers around `PyObject *`, helpers for reference ownership, formatting calls into Python C API argument strings, structured-data conversion hooks, Python exception transport, Python file bridging, and script execution entry points.

The file is explicitly transitional: its opening comments mark most non-`Expected`/`Error` APIs as deprecated because Python C API failures need stronger exception propagation.

## Important APIs/data structures

- `GIL` ensures and releases the Python GIL for a scope.
- `PyObjectType` classifies Python values into LLDB-relevant categories such as none, integer, dictionary, list, string, bytes, module, callable, tuple, and file.
- `PyRefType` records whether a wrapper receives a borrowed or owned Python reference.
- `Take<T>()` and `Retain<T>()` convert owned and borrowed `PyObject *` values into typed wrappers.
- `NullTerminated` materializes an LLVM `Twine` as a null-terminated `const char *` for Python C APIs.
- `PythonFormat<T>` maps C++ argument types to Python `Py_BuildValue`/call format characters.
- `PythonObject` is the base wrapper with reference ownership, type inspection, method calls, attribute lookup, truth testing, numeric conversion, and structured-data conversion.
- `TypedPythonObject<T>` gates construction on each type's `Check()` method.
- Typed wrappers include `PythonBytes`, `PythonByteArray`, `PythonString`, `PythonInteger`, `PythonBoolean`, `PythonList`, `PythonTuple`, `PythonDictionary`, `PythonModule`, `PythonCallable`, and `PythonFile`.
- `PythonException` is an `llvm::ErrorInfo` subtype representing a captured active Python exception.
- `PythonScript` lazily compiles a helper script that must define `main`.
- `StructuredPythonObject` stores an owned Python object inside `StructuredData::Generic`.

## Control flow

Most Python API wrappers follow a common contract: validate non-null state, call the Python C API, return `Expected<T>` on success, and return `PythonException` or a string error on failure. The deprecated methods usually return empty typed objects and consume errors.

`PythonObject::CallMethod()` and `Call()` build Python format strings at compile time from `PythonFormat<T>` specializations. Arguments that derive from `PythonObject` are passed as raw `PyObject *`.

Typed wrappers use `TypedPythonObject<T>` so a wrong Python type creates an invalid wrapper. If the incoming reference was owned and the type check fails, the constructor decrefs it to avoid leaks.

`unwrapOrSetPythonException()` is designed for the C++ to Python boundary. It extracts `Expected<T>` values; on error it either restores a captured `PythonException` or sets a generic Python exception string.

`StructuredPythonObject` takes ownership of a Python object by releasing a `PythonObject`; on destruction it temporarily recreates an owned wrapper to release the reference.

## Dependencies

- `lldb-python.h` must be included before most Python-facing declarations.
- `lldb/Host/File.h` supplies LLDB file abstractions for `PythonFile`.
- `lldb/Utility/StructuredData.h` supplies the structured-data target types.
- LLVM `ArrayRef`, `Twine`, `StringRef`, `SmallString`, `Expected`, and `Error` are central to argument passing and error propagation.
- Python C API types and functions are required throughout the declarations.

## Integration points

- `ScriptInterpreterPythonImpl` uses these wrappers for session dictionaries, module imports, Python command execution, scripted object storage, and IO redirection.
- `SWIGPythonBridge.h` consumes `PythonObject` and `StructuredPythonObject` for SB object wrapping and callback results.
- `PythonFile` bridges Python's `io` system with LLDB's host file and stream infrastructure.
- `StructuredData` conversions let Python plugins return values to LLDB subsystems without exposing raw Python pointers.
- The `RunString` and `RunSimpleString` declarations provide low-level execution primitives for interpreter startup and embedded scripts.

## Risks

- The file itself documents a major risk: many methods can call Python APIs that fail but do not correctly preserve or propagate the exception.
- Default-constructible invalid wrappers require every caller to check validity; otherwise null dereferences are possible.
- Reference ownership contracts are strict. Passing an owned reference to `Retain<>` or a borrowed reference to `Take<>` causes leaks or premature decrefs.
- `PythonFormat` must remain synchronized with Python C API format rules, especially for pointer-like wrapper types.
- `StructuredPythonObject` stores a raw pointer in generic structured data, so lifetime and GIL discipline are critical.

## Test/build signals

- Compile-time signals include missing Python headers, unsupported Python versions, incorrect `Expected`/`Error` use, and template format specialization failures.
- Python debug builds can expose outstanding exceptions after API calls, matching the file's warning.
- Unit or integration coverage should exercise reference ownership, invalid wrappers, type mismatches, dictionary/list conversion, file conversion, and exception restoration.
- ABI-sensitive builds should test both normal and limited Python API configurations through `lldb-python.h`.
