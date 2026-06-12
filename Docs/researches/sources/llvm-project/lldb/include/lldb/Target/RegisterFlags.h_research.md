# Research: sources/llvm-project/lldb/include/lldb/Target/RegisterFlags.h

## Purpose
`RegisterFlags.h` models bitfield layouts for register values and optional enumerations for field values. It supports displaying register flags as tables, logging/debug dumping, reversing field order for endian-sensitive synthetic types, and emitting GDB remote target XML.

## Important APIs/Data Structures
`FieldEnum` owns an ID and vector of `Enumerator { uint64_t value, std::string name }`. It can emit XML and dump to a log.

`RegisterFlags::Field` stores field name, least/most significant bit positions, and optional enum type. APIs compute size, mask, max value, extracted value, overlap, padding distance, XML, log output, and ordering/equality.

`RegisterFlags` stores an ID, byte size, and vector of fields. APIs include `SetFields`, `DumpEnums`, `ReverseFieldOrder`, `GetFields`, `GetID`, `GetSize`, `DumpToLog`, `AsTable`, `ToXML`, and `EnumsToXML`.

## Control Flow
Constructors and `SetFields` accept fields and normalize/validate assumptions implemented in the corresponding source file. Display paths derive masks and values from field positions. XML output emits enum types before fields, using a `StringSet` to prevent duplicate enum definitions.

`ReverseFieldOrder` iterates fields and rebuilds a value with field payloads packed in reverse presentation order, which is useful when generating bitfield struct views for opposite endian expectations.

## Dependencies
The header uses STL strings/vectors, `stdint.h`, `llvm::StringSet`, and forward declarations for `Stream` and `Log`.

## Integration Points
Register descriptions can attach `RegisterFlags` to architecture register metadata. GDB remote server XML generation uses `ToXML` and `EnumsToXML`. Register display commands can use `AsTable` and enum dumps to present flag registers.

## Risks
Bit numbering assumptions are strict: start is LSB, end is MSB, and fields must be valid. Overlaps or incorrectly ordered fields can make displays and XML wrong. XML escaping for reserved field-name characters is essential for remote clients. Reversing field order preserves values but changes positions, so it must be applied only for the intended bitfield struct presentation.

## Test/Build Signals
Tests should cover single-bit and multi-bit fields, masks, max values, extraction, overlap detection, padding distance, field sorting, enum XML de-duplication, XML escaping, table splitting by max width, `DumpEnums`, and endian-oriented `ReverseFieldOrder`.
