# Research: sources/llvm-project/lldb/test/API/commands/expression/completion/sys/reserved.h

## Purpose
C++ fixture for the `sys` LLDB expression test scenario.

## Important APIs/Data Structures
- `type MyVec`
- `function __func()`
- `function _Func()`
- `global __mem`
- `global _Mem`

## Control Flow
helper functions provide callable targets or observable values for expression evaluation

## Dependencies
- No external headers are included; it depends mainly on compiler-generated debug info and the LLDB harness.

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: none in the listed subset. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- The fixture is small but tightly coupled to expression-parser expectations; changing names or values can invalidate test assertions in sibling files.

## Test and Build Signals
callable/inspectable functions include `__func`, `_Func`.

## Source Notes
- Lines: 9; bytes: 88.
