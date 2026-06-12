# Research: sources/llvm-project/lldb/examples/python/pytracer.py

## Purpose
`pytracer.py` demonstrates Python tracing with `sys.settrace`, including generic logging and LLDB-aware formatting for callbacks invoked from LLDB's embedded Python interpreter.

## Important APIs and Data Structures
`TracebackFancy`, `ExceptionFancy`, `CodeFancy`, `ArgsFancy`, and `FrameFancy` are wrapper classes around traceback, exception, code, argument, and frame objects. They provide friendlier methods for names, filenames, locals, line numbers, arguments, varargs, keyword args, and recursive traceback printing.

`TracerClass` defines the event-method interface: `callEvent`, `lineEvent`, `returnEvent`, `exceptionEvent`, `cCallEvent`, `cReturnEvent`, and `cExceptionEvent`. `tracer_impl` is the active tracer. `the_tracer_entrypoint()` dispatches Python trace events to the active implementation. `enable()` installs the trace function, and `disable()` removes it. `LoggingTracer` prints all events, while `LLDBAwareTracer` suppresses module noise, treats `run_one_line` specially, detects calls from LLDB, and filters internal dictionaries.

## Control Flow
When tracing is enabled, Python invokes `the_tracer_entrypoint(frame, event, args)` on traceable events. For `call`, `line`, and `exception`, the tracer method's return value controls whether tracing continues into that frame; falsey values return `None` and stop local tracing. Return and C-level events are logged and usually do not continue tracing. The `__main__` section enables `LoggingTracer`, runs sample functions, handles a division-by-zero exception, then disables tracing.

## Dependencies
The file uses only the Python standard library: `sys`, `inspect`, and `collections.OrderedDict`. It does not import `lldb`; LLDB awareness is based on frame names, caller files, and argument names.

## Integration Points
The intended LLDB integration is embedding the tracer in LLDB's Python interpreter to watch command callbacks and script execution. `LLDBAwareTracer` specifically recognizes LLDB-originated frames with empty caller filenames and suppresses `dict`/`internal_dict` values.

## Risks
The file has Python 2 artifacts: `__nonzero__`, duplicate `ExceptionFancy.__init__` definitions, and references such as `frame.exc_type` in the overwritten constructor. `ArgsFancy.getNumArgs()` omits `self` in its signature. Tracing every line can produce huge output and perturb timing or reentrancy. The LLDB-specific heuristics depend on frame names and line numbers, so they are brittle.

## Test/Build Signals
The built-in sample run exercises calls, returns, keyword args, varargs, and exception reporting. For LLDB use, a smoke signal is enabling `LLDBAwareTracer` around an LLDB Python command and confirming that user callback frames are printed while internal dictionary noise is reduced.
