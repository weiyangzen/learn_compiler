# Research: sources/llvm-project/lldb/source/Symbol/Variable.cpp

## Purpose
Implements LLDB's symbol-level variable abstraction: names, type lookup, declaration printing, scope/location validation, expression-path resolution, location dumping, and command completion for frame variables.

## Important APIs/data structures
`Variable` stores `Mangled`, `SymbolFileTypeSP`, `ValueType`, owner scope, scope ranges, declarations, DWARF location lists, and flags such as external/artificial/static member. Static helper routines drive autocomplete by traversing `CompilerType` fields and base classes.

## Control flow
Language inference checks mangled name first, then owner function or compile unit. Scope checks distinguish globals/statics/thread-locals from arguments/locals and then compare lexical blocks and address ranges. `GetValuesForVariableExpressionPath` recursively handles `*` and `&`, extracts the root variable name by regex, invokes a callback to fill a `VariableList`, creates `ValueObjectVariable` instances, and applies any member/index expression path. Autocomplete parses operators and identifiers, then completes variables or member fields.

## Dependencies
Uses symbol context classes, `DWARFExpressionList`, `ABI`, `Process`, `StackFrame`, `Target`, `RegisterContext`, `ValueObjectVariable`, `CompilerType`, and LLDB regular expressions/logging.

## Integration points
Used by `frame variable`, expression evaluation, variable completion, debug-info symbol files, and value-object presentation.

## Risks
Location validity depends on file-vs-load address conversion and current frame code address. Expression-path parsing is intentionally limited and reports generic errors in several failure paths. Autocomplete can recurse through base classes and depends on valid forward compiler types.

## Test/build signals
Covered by variable scope/location-list tests, frame-variable expression-path tests, completion tests, and language-specific field/base-class type tests.
