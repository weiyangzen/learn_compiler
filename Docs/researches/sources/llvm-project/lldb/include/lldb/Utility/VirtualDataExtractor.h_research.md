# Research: sources/llvm-project/lldb/include/lldb/Utility/VirtualDataExtractor.h

## Purpose
Defines a `DataExtractor` subclass that translates virtual offsets through a lookup table before reading a physical backing buffer.

## Important APIs/Data Structures
`VirtualDataExtractor` extends `DataExtractor` and owns a `LookupTable` alias of `RangeDataVector<offset, offset, offset>`, mapping virtual ranges to physical offsets. It overrides data access, subset creation, byte-size queries, `SetData`, and unchecked integer reads.

## Control Flow
Read paths locate a lookup entry, validate that the virtual read stays within a single mapped range, translate to physical offset, and delegate to backing data. `GetByteSize` reports virtual size, while `BytesLeft` intentionally reports physical bytes for base-class internals.

## Dependencies
Depends on LLDB `DataExtractor`, `RangeMap`, and `lldb-types`.

## Integration Points
Useful for debug data formats where logical address ranges are sparse or remapped onto compact binary data.

## Risks
Reads cannot cross mapping boundaries; callers must split such reads. Confusing virtual and physical byte sizes can cause truncation or overread bugs. Lookup-table correctness is critical.

## Test/Build Signals
Tests should cover sparse mappings, boundary reads, subset extractors, unchecked reads, and reset behavior when replacing data.
