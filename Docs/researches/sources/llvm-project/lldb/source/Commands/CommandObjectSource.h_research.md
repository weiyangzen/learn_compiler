# Research: sources/llvm-project/lldb/source/Commands/CommandObjectSource.h

## Purpose
This header declares `CommandObjectMultiwordSource`, the top-level command object for LLDB source-code inspection commands.

## Important APIs/data structures
- `CommandObjectMultiwordSource` derives from `CommandObjectMultiword`.
- It exposes a constructor and overridden destructor.

## Control flow
There is no runtime control flow in the header. The implementation registers `source info`, `source list`, and `source cache`.

## Dependencies
It depends only on `lldb/Interpreter/CommandObjectMultiword.h`, keeping source manager, module, symbol, process, and option dependencies private to the `.cpp`.

## Integration points
The class connects the command interpreter to source lookup, source listing, and source cache management commands.

## Risks
The source command family depends heavily on debug information and target state, but the header's direct risk is limited to command registration compatibility.

## Test/build signals
Build coverage comes from compiling `CommandObjectSource.cpp`. Runtime checks should verify `help source`, `source info`, `source list`, and `source cache` command availability.
