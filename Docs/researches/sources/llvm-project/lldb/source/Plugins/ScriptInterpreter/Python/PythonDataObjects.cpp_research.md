# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/PythonDataObjects.cpp

## Purpose

`PythonDataObjects.cpp` implements the C++ wrappers declared in `PythonDataObjects.h`. It centralizes Python C API reference management, type conversion, exception capture, structured-data conversion, Python file bridging, callable introspection, and script execution helpers used by LLDB's Python interpreter plugin.

The file is the runtime support layer that lets higher-level interpreter code manipulate Python objects through RAII-like C++ classes while preserving enough Python exception state to report errors through LLVM `Error`/`Expected` and LLDB `Status`.

## Important APIs/data structures

- `PythonObject` owns or borrows `PyObject *` references, decrements them in `Reset()`, exposes `Repr()`, `Str()`, `ResolveName()`, typed integer conversion, and conversion to `StructuredData`.
- `PythonBytes`, `PythonByteArray`, `PythonString`, `PythonInteger`, `PythonBoolean`, `PythonList`, `PythonTuple`, and `PythonDictionary` implement type checks, accessors, mutation helpers, and structured-data projection.
- `PythonModule` wraps module import and module dictionary access.
- `PythonCallable::GetArgInfo()` runs a small embedded `inspect.signature` script to compute maximum positional argument count and varargs support.
- `PythonFile` converts between Python IO objects and LLDB `FileSP`.
- `PythonException` captures the active Python exception with type, value, traceback, and a cached representation; it can restore the exception or format a backtrace.
- Internal file adapters `OwnedPythonFile`, `SimplePythonFile`, `PythonIOFile`, `BinaryPythonFile`, and `TextPythonFile` bridge Python file-like objects into LLDB's `File` abstraction.
- `PythonScript`, `runStringOneLine()`, `runStringMultiLine()`, `RunString()`, and `RunSimpleString()` compile and execute Python code.

## Control flow

Object creation routes through typed constructors, `Take<>`, or `Retain<>`. Borrowed references are incremented in `PythonObject`, owned references are consumed as-is, and destruction calls `Reset()` with the GIL held when Python is still initialized.

Simple conversion calls first validate `m_py_obj`, call a Python C API, then translate Python failure into `PythonException` through `exception()`. Older deprecated helpers consume errors and return empty wrapper objects, while newer methods return `Expected` or `Error`.

`PythonObject::CreateStructuredObject()` dispatches on `GetObjectType()` and delegates to typed wrappers. Python dictionaries and sequences are walked element by element, converting each nested Python value to `StructuredData`.

`PythonCallable::GetArgInfo()` lazily initializes a `PythonScript` containing a `main(f)` helper, calls it on the callable, and reads `count` and `has_varargs` attributes from the result.

`PythonFile::ConvertToFile()` first tries `PyObject_AsFileDescriptor()`. If the object exposes a descriptor, LLDB can use `NativeFile` or `SimplePythonFile`; if not, it falls back to `ConvertToFileForcingUseOfScriptingIOMethods()`, which detects `io.TextIOBase`, `io.RawIOBase`, or `io.BufferedIOBase` and creates text or binary adapters that call the Python object's `read`, `write`, `flush`, and `close` methods.

Script helpers compile code with `Py_CompileString`, evaluate via `PyEval_EvalCode`, and wrap the result as a `PythonObject`. One-line execution first tries `Py_eval_input`, then falls back to `Py_single_input`.

## Dependencies

- Python C API from `lldb-python.h`.
- LLDB file and structured-data types: `File`, `NativeFile`, `FileSP`, `StructuredData`, `Status`, `Stream`.
- LLDB host support from `FileSystem` and logging from `LLDBLog`/`Log`.
- LLVM support libraries: `Expected`, `Error`, `Twine`, `StringRef`, `ScopeExit`, `ConvertUTF`, `Errno`, and casting helpers.
- `ScriptInterpreterPython.h` for interpreter-level path and plugin declarations used by this support layer.

## Integration points

- `ScriptInterpreterPython.cpp` uses these wrappers for session dictionaries, module lookup, command execution, IO redirection, script object conversion, and SWIG callback results.
- SWIG boundary code uses `unwrapOrSetPythonException()` to turn LLVM errors back into active Python exceptions.
- LLDB command, breakpoint, formatter, synthetic provider, and scripted-interface paths receive `StructuredData` objects produced by `CreateStructuredObject()`.
- Python `sys.stdin`, `sys.stdout`, and `sys.stderr` integration depends on `PythonFile::FromFile()` and `ConvertToFile()`.
- Embedded interpreter utilities call `RunSimpleString()`, `runStringOneLine()`, and `runStringMultiLine()`.

## Risks

- The header warns that much of this API is exception-unsafe. Some methods still clear or consume Python exceptions and return empty objects, which can hide failures.
- Reference ownership is subtle. Incorrect use of `Take<>`, `Retain<>`, `release()`, or typed constructors can leak references or decref borrowed objects.
- Several wrappers assume the GIL is already held; missed locking around Python C API calls can corrupt interpreter state.
- `PythonCallable::Check()` releases a `PythonObject` while checking descriptors, so local ownership details need care.
- `TextPythonFile::Read()` estimates UTF-8 character capacity by dividing bytes by six and rejects buffers smaller than six bytes, which may surprise callers expecting byte-oriented reads.
- `RunSimpleString()` does not decref the successful result from `RunString()`, so users should inspect ownership if changing this path.

## Test/build signals

- Build failures usually surface as Python C API version or stable ABI mismatches, missing LLDB file APIs, or `Expected`/`Error` type mismatches.
- Runtime signals include Python exceptions restored by `PythonException::Restore()`, printed exceptions from deprecated paths, and LLDB `Status` failures from file conversion.
- Useful behavioral tests are object round-trips to `StructuredData`, callback argument introspection, file-like object conversion for descriptor and non-descriptor streams, and one-line versus multi-line script execution.
- GIL and reference-count bugs are best exposed by repeated interpreter startup/shutdown, command execution, redirected IO, and Python debug builds.
