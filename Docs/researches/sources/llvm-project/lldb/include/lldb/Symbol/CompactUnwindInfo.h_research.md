# Research: sources/llvm-project/lldb/include/lldb/Symbol/CompactUnwindInfo.h

## Purpose
Declares parser and unwind-plan construction support for compact unwind sections, primarily used on Darwin-style object files.

## Important APIs/Data Structures
`CompactUnwindInfo` owns an `ObjectFile`, section, data extractor, validity/index flags, header/index/function-info structs, and mutex-protected parsing state. Public APIs include `GetUnwindPlan` and `IsValid`; private helpers scan indexes, search regular/compressed second-level pages, find LSDA data, and create plans for x86_64, i386, arm64, and armv7.

## Control Flow
The first query validates and scans the compact-unwind index. Address lookup binary-searches the relevant page, decodes compact entries, optionally finds personality/LSDA data, and writes an architecture-specific `UnwindPlan`.

## Dependencies
Depends on `ObjectFile`, `UnwindPlan`, `DataExtractor`, `RangeMap`, mutex/vector storage, and LLDB private declarations.

## Integration Points
Integrated by unwind-table and function-unwinder selection as a fast object-file unwind source before or alongside DWARF CFI.

## Risks
Compact unwind formats vary by architecture and page kind. Lazy index scanning must be thread-safe. A wrong personality/LSDA or encoding decode can produce plausible but incorrect unwind plans, making failures hard to diagnose.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
