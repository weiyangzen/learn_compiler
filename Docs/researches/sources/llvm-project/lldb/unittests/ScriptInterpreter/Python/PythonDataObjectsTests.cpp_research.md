# Research: sources/llvm-project/lldb/unittests/ScriptInterpreter/Python/PythonDataObjectsTests.cpp

## Purpose
This large test suite validates LLDB's C++ wrapper classes around Python objects, including ownership, type checks, name resolution, conversion to `StructuredData`, callable introspection, file wrapping, script execution, and exception handling.

## Important APIs/Data Structures
The fixture derives from `PythonTestSuite`, initializes `PythonModule` handles for `sys`, `__main__`, and builtins, and uses `SubsystemRAII<FileSystem>`. Tested wrappers include `PythonObject`, `PythonModule`, `PythonInteger`, `PythonBoolean`, `PythonBytes`, `PythonByteArray`, `PythonString`, `PythonList`, `PythonTuple`, `PythonDictionary`, `PythonCallable`, `PythonFile`, and conversion helpers such as `Take`, `As`, `RunString`, and structured object creation.

## Control Flow
Tests first cover reference ownership, reset behavior, borrowed references, dotted and dictionary-based name resolution, primitive wrappers, strings/bytes, lists, tuples, dictionaries, and conversion into `StructuredData`. Later tests check callable invocation and argument counting for lambdas, bound/unbound/class/static methods, callable instances, and classes. The remaining tests wrap `/dev/null` as a Python file, inspect object attributes, preserve large unsigned integers through structured data, run Python scripts, capture exceptions, and exercise helper run APIs.

## Dependencies
Dependencies include `lldb-python.h`, `PythonDataObjects.h`, `ScriptInterpreterPython.h`, `PythonTestSuite.h`, LLDB filesystem/host support, `StructuredData`, LLVM expected-error matchers, GoogleTest, and the embedded Python C API.

## Integration Points
These wrappers are foundational for LLDB Python scripting, synthetic providers, commands, formatters, and API data interchange. The tests run against the same embedded Python runtime configured by `PythonTestSuite`.

## Risks
The suite is broad but Python-version-sensitive around callable introspection and diagnostic behavior. Some callback paths are backed by stubs in `PythonTestSuite.cpp`, so real SWIG integration is not covered here.

## Test/Build Signals
Passing tests signal that Python object lifetime management, wrapper type conversions, structured data bridging, and callable/script helpers work in the embedded interpreter.
