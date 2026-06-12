# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatterSection.h

## Purpose
Declares helpers for loading type summaries and data formatters embedded in binary modules.

## Important APIs/Data Structures
Two module-level functions are exposed: `LoadTypeSummariesForModule(lldb::ModuleSP)` and `LoadFormattersForModule(lldb::ModuleSP)`.

## Control Flow
When a module is loaded or inspected, callers pass it to these functions. The implementation locates formatter-related sections, decodes summaries or bytecode, and registers them with the formatter system.

## Dependencies
Depends on `ModuleSP` and LLDB enumeration/forward declarations.

## Integration Points
Connects object-file sections authored by program/library producers to LLDB's data visualization registry.

## Risks
Malformed embedded formatter sections must not corrupt formatter state. Module lifetime and duplicate loading need clear handling.

## Test/Build Signals
Tests should use modules with valid, absent, duplicate, and malformed formatter sections and verify resulting registered summaries/bytecode formatters.
