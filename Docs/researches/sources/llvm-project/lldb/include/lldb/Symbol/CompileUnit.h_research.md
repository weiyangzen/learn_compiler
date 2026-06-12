# Research: sources/llvm-project/lldb/include/lldb/Symbol/CompileUnit.h

## Purpose
Declares LLDB representation of a source compile unit, including functions, line tables, support files, imported modules, macros, and variables.

## Important APIs/Data Structures
`CompileUnit` derives from `enable_shared_from_this`, `ModuleChild`, and `SymbolContextScope`. It stores language, primary/support files, line table, debug macros, imported modules, variable list, functions by UID, user data, flags, and optimization state. APIs cover construction, function addition/iteration/search, symbol-context calculation, language/support-file/line-table/debug-macro lazy access, external-module iteration, variable-list access, function lookup by UID, setters for parser-populated data, source-location resolution, and optimization checks.

## Control Flow
Symbol-file plugins create compile units with identity and primary file information, then lazily populate functions, support files, line tables, macros, and variables. Query paths resolve source locations to symbol contexts or line entries, often triggering parser callbacks when flags indicate data is not parsed yet.

## Dependencies
Depends on module child support, source-location specs, debug macros, functions, line tables, source modules, file lists, streams, user ids, LLDB enumerations/forwards, and LLVM dense maps/sets.

## Integration Points
Integrated by module symbol vendors, source breakpoint resolution, stack/source display, variable lookup, and debug-info parsing.

## Risks
Lazy parse flags must be correct to avoid repeated parsing or missing data. Function UID maps and support-file indices must stay consistent with symbol-file plugins. Source path remapping and language caching can affect breakpoints and expression parsing.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
