# Research: sources/llvm-project/lldb/utils/TableGen/LLDBTableGenUtils.h

## Purpose
Declares shared types and helpers for LLDB TableGen backends.

## Important APIs/Data Structures
RecordsByName typedef, getRecordsByName(ArrayRef<const Record *>, StringRef).

## Control Flow
The header forward-declares RecordKeeper and Record, includes LLVM ArrayRef/StringRef, defines a map from std::string to vectors of Record pointers, and declares the grouping helper.

## Dependencies
Depends on LLVM ADT ArrayRef/StringRef and standard map/string/vector.

## Integration Points
Included by LLDB TableGen backend implementations that need to group records before emission.

## Risks
The map orders groups lexicographically by std::string, which may influence generated output order.

## Test/Build Signals
Compile-time signal is consistent helper type use across emitters.
