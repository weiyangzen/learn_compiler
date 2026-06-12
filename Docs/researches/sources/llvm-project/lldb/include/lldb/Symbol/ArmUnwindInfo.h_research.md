# Research: sources/llvm-project/lldb/include/lldb/Symbol/ArmUnwindInfo.h

## Purpose
Declares support for ARM EHABI unwind information extracted from object files.

## Important APIs/Data Structures
`ArmUnwindInfo` owns an `ObjectFile`, section pointer, data extractors for exception index/table data, and a sorted vector of `ArmExidxEntry` records. Public APIs include construction/destruction, `GetUnwindPlan`, and helpers for exception-handling table lookup and byte extraction.

## Control Flow
On demand, the object-file sections are parsed into index entries. `GetUnwindPlan` finds the entry for an address, reads EHABI data, and fills an `UnwindPlan`. Helper methods locate table data and read packed bytes from unwind words.

## Dependencies
Depends on `ObjectFile`, `DataExtractor`, `RangeMap`, LLDB private declarations, and vector storage.

## Integration Points
Integrated by unwind-table code and `FuncUnwinders` as one source of architecture-specific unwind plans for ARM targets.

## Risks
ARM unwind encodings are compact and endian-sensitive. Address range matching, prel31 decoding, and table bounds must be exact or unwinding fails. The header exposes raw pointers to table data, so implementation must ensure backing data remains valid.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
