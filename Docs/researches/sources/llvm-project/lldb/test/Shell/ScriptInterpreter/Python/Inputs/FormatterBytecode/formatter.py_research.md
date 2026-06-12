# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Inputs/FormatterBytecode/formatter.py

## Purpose
This Python module tests LLDB data formatter behavior when formatter logic is expressed as bytecode instead of normal Python field-walking code.

## Important APIs/Data Structures
`__lldb_init_module` registers a category, synthetic provider, and summary provider for `MyOptional<...>`. `stringify` formats bytecode for tracing, and `evaluate` assembles and interprets stack-machine assembly through `formatter_bytecode`. `MyOptionalSummaryProvider` and `MyOptionalSynthProvider` encode formatter logic as assembly strings.

## Control Flow
On import, LLDB registers the providers. When LLDB asks for a summary or synthetic child, the provider builds an assembly program, assembles it, interprets it against `SBValue` inputs, and returns the resulting summary, child count, index, or dereferenced child.

## Dependencies
It depends on LLDB's Python API, a `formatter_bytecode` module providing `assemble` and `interpret`, and the `MyOptional` field layout in `MyOptional.cpp`.

## Integration Points
The module is imported by shell tests that stop in a target and ask LLDB to format `MyOptional<int>`. The provider methods exercise SBValue APIs such as child lookup, type lookup, value extraction, casting, and summary retrieval.

## Risks
The hand-built bytecode strings are fragile and hard to diagnose. Trace printing is intentionally verbose and may affect FileCheck expectations if tests do not account for it.

## Test and Build Signals
Good signals are formatter registration succeeding, bytecode assembly producing trace output, and LLDB rendering empty and engaged optionals correctly.
