# Research: sources/llvm-project/lldb/utils/TableGen/LLDBTableGenUtils.cpp

## Purpose
Implements shared helper logic for LLDB TableGen backends.

## Important APIs/Data Structures
getRecordsByName, RecordsByName, llvm::Record::getValueAsString.

## Control Flow
The helper iterates records, reads a named string-valued field from each record, and appends the record into a map keyed by that field value.

## Dependencies
Depends on LLDBTableGenUtils.h and LLVM TableGen Record.h.

## Integration Points
Used by option and property emitters to group records by Command or Definition before generating macro-guarded sections.

## Risks
All records are expected to have the requested field with string values; malformed TableGen definitions will fail through LLVM Record access.

## Test/Build Signals
Build-time generator behavior: grouped output order and content depend on this helper.
