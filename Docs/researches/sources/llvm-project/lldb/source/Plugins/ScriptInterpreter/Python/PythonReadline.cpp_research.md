# Research: sources/llvm-project/lldb/source/Plugins/ScriptInterpreter/Python/PythonReadline.cpp

## Purpose

`PythonReadline.cpp` implements LLDB's small Python readline compatibility module when LLDB is built on Linux with libedit support. Its goal is to prevent Python from loading a GNU readline-backed module into an LLDB process that already uses libedit readline compatibility symbols.

The implementation provides a module named `lldb_editline` and installs `PyOS_ReadlineFunctionPointer` so Python interactive input uses libedit's `readline()`.

## Important APIs/data structures

- `readline_module` is a `PyModuleDef` with module name `lldb_editline`, documentation, and no exported Python methods.
- `simple_readline(FILE *stdin, FILE *stdout, const char *prompt)` is the installed `PyOS_ReadlineFunctionPointer` callback.
- `initlldb_readline()` sets `PyOS_ReadlineFunctionPointer` and returns `PyModule_Create(&readline_module)`.
- Libedit globals `rl_instream` and `rl_outstream` are assigned from Python's requested stdio handles.

## Control flow

The file is compiled only when `LLDB_USE_LIBEDIT_READLINE_COMPAT_MODULE` is defined by the header. During Python initialization, `ScriptInterpreterPython.cpp` registers `initlldb_readline` as Python's built-in `readline` module initializer.

When Python needs a line of input, it calls `simple_readline()`. The helper points libedit at Python's input and output streams, calls `readline(prompt)`, and handles EOF by returning an allocated empty string. Non-empty lines are added to history. The returned buffer is allocated with `PyMem_RawMalloc`, copied from libedit's allocation, newline-terminated, and returned to Python.

## Dependencies

- `PythonReadline.h` provides the conditional compilation macro and Python declaration.
- Python C API provides `PyMODINIT_FUNC`, `PyModuleDef`, `PyModule_Create`, `PyOS_ReadlineFunctionPointer`, and `PyMem_RawMalloc`.
- `<editline/readline.h>` provides libedit readline compatibility APIs and globals.
- Standard C functions are used for allocation/copy details through included headers.

## Integration points

- `InitializePythonRAII` in `ScriptInterpreterPython.cpp` appends this initializer under the Python module name `readline` before Python starts.
- The embedded Python interpreter loop indirectly depends on this hook for interactive input.
- The module intentionally exposes no readline methods; its integration point is the global Python readline callback, not a rich Python module API.

## Risks

- This is Linux and libedit specific; builds outside the guarded configuration get no implementation from this file.
- The compatibility module avoids GNU readline symbol conflicts but does not implement the full Python readline module API, so Python code expecting readline functions may not work.
- Memory ownership crosses libedit and Python allocators. The code frees libedit's line with `free()` and returns a Python raw allocation, which must stay aligned with each library's expectations.
- If `PyMem_RawMalloc` fails, the function can return null after a successful `readline()`, leaving Python to handle allocation failure.

## Test/build signals

- Build signals are gated by `LLDB_ENABLE_LIBEDIT` and `defined(__linux__)`; missing libedit headers or wrong Python include order will fail compilation.
- Runtime validation is interactive: entering LLDB's embedded Python prompt should read lines, preserve non-empty history, and avoid loading GNU readline.
- Regression tests should check that Python initialization succeeds with libedit-linked LLDB and that EOF produces a clean interpreter exit rather than a crash.
