# Research: sources/llvm-project/lldb/examples/python/in_call_stack.py

## Purpose
This module defines a breakpoint command predicate that only stops when a named function or symbol appears somewhere in the current call stack. It is installed through an LLDB command alias named `in_call_stack`.

## Important APIs/Data Structures
`__lldb_init_module` creates an alias for `breakpoint command add --python-function <module>.in_call_stack -k name -v %1`. `in_call_stack(frame, bp_loc, arg_dict, _)` reads the configured `name` from `arg_dict`, iterates `frame.GetThread().frames`, and checks both `GetSymbol().GetName()` and `GetFunction().GetName()`.

## Control Flow
When the breakpoint command callback fires, it extracts the desired substring, scans every frame in the stopped thread, and returns `True` immediately if any symbol or function name contains that substring. If no match is found, it returns `False`.

## Dependencies
The module has no explicit imports and relies on LLDB's breakpoint command callback API and SBFrame/SBThread/SBSymbol/SBFunction objects passed by LLDB.

## Integration Points
Users import the module into LLDB, then use the installed alias as part of breakpoint command setup. The callback return value controls whether the breakpoint should stop.

## Risks
The local variable `found` is unused. Substring matching can produce false positives. Symbol/function names can be `None`, and the code assumes `GetName()` returns a string once the symbol/function object is truthy. Alias syntax is tightly coupled to LLDB command behavior.

## Test/Build Signals
There are no tests. Manual validation requires setting a breakpoint command with `in_call_stack <name>` in a program with nested calls and confirming the breakpoint only stops when the stack contains the selected name.
