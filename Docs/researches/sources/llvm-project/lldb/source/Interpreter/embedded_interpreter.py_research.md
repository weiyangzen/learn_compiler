# Research: sources/llvm-project/lldb/source/Interpreter/embedded_interpreter.py

## Purpose
Provides the embedded Python interpreter support code used by LLDB. It configures readline completion when available, defines LLDB-specific exit handling, and exposes helpers for interactive sessions and one-line Python execution.

## Important APIs and Data Structures
- `have_readline` records whether readline/rlcompleter setup succeeded.
- `LLDBExit` is a local `SystemExit` subclass used for `exit`/`quit` commands without terminating LLDB unexpectedly.
- `g_run_one_line_str` can hold code that is difficult to escape through direct input.
- `run_python_interpreter` and `run_one_line` are entry points called from the native interpreter layer.

## Control Flow
The module tries to import readline and configures tab completion differently for libedit versus readline. `strip_and_check_exit` trims input and raises `LLDBExit` for bare `exit` or `quit`. Interactive mode chooses `input` for TTYs and a stdio reader otherwise. One-line execution uses `code.InteractiveConsole`, appending a newline so one-line control-flow statements execute correctly.

## Dependencies
Depends on Python standard modules `sys`, `builtins`, `code`, `traceback`, and optionally `readline`/`rlcompleter`, plus the embedded `lldb` Python module.

## Integration Points
Loaded by LLDB's Python script interpreter to implement REPL behavior and `script` one-liners. It complements the C++ `ScriptInterpreter`/Python plugin IO redirection path.

## Risks
Readline behavior varies by platform and backend; the file has explicit libedit detection. Bare `exit`/`quit` are intercepted, but `quit()`/`exit()` still behave through Python's normal mechanisms. One-line code execution through `runsource` may surface exceptions directly to script output.

## Test/Build Signals
Tests should cover TTY and non-TTY input functions, `exit`/`quit` interception, one-line control-flow execution, `g_run_one_line_str` fallback, and readline/libedit completion setup where available.
