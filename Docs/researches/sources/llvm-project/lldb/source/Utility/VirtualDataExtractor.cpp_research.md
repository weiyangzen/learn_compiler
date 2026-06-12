# Research: sources/llvm-project/lldb/source/Utility/VirtualDataExtractor.cpp

## Purpose
Extends `DataExtractor` so callers can read from virtual address ranges mapped onto physical buffer offsets. It supports sparse or remapped virtual layouts without exposing invalid gaps as contiguous memory.

## Important APIs/Data Structures
`VirtualDataExtractor` owns a sorted `LookupTable` of virtual range entries whose `data` field is the physical offset. Key APIs include constructors, `FindEntry`, `ValidateVirtualRead`, virtual-address overrides for `GetData` and `PeekData`, `SetData` overloads, `ResetLookupTableToMatchPhysical`, byte-size/bytes-left helpers, unchecked integer readers, `GetSubsetExtractorSP`, and array-ref `GetData`.

## Control Flow
Constructors sort the lookup table. Reads locate the containing virtual entry, assert that the requested range does not cross entries, translate to physical offset, validate physical size, delegate to base `DataExtractor`, and advance virtual offsets on success. Subset extraction is limited to a single entry.

## Dependencies
Depends on `VirtualDataExtractor.h`, base `DataExtractor`, `DataBufferSP`, LLDB byte-order/address-size typedefs, and assertions.

## Integration Points
Debug formats or memory images with virtual-to-physical mappings can use this while preserving `DataExtractor` read APIs. Subset extraction hands back plain `DataExtractor` views over contiguous physical data.

## Risks
Cross-entry reads assert and fail; callers must split reads across mapping boundaries. Mutating data after initialization is treated as unexpected and resets mapping only after assertions. `GetData()` returns only the first contiguous region containing virtual address 0.

## Test/Build Signals
Tests should cover sorted lookup, virtual-to-physical reads, invalid gaps, cross-boundary reads, offset advancement, unchecked reads on valid addresses, subset extraction, reset-to-physical behavior, and byte-size calculations.
