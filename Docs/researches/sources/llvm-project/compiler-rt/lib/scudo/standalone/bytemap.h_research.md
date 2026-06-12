# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/bytemap.h

## Purpose
This header defines a simple fixed-size byte map used by Scudo metadata paths that need an index-to-byte table.

## Important APIs/Data Structures
`FlatByteMap<Size>` owns a zero-initialized `u8 Map[Size]` and provides `init`, `unmapTestOnly`, `set`, `operator[]`, `disable`, and `enable`.

## Control Flow
Initialization checks the map is zeroed. `set` asserts the index is in range and the slot has not already been set, then writes the value. Lookup returns the byte at an index. Test-only unmap clears the array.

## Dependencies
It includes Scudo atomic helpers, common definitions, and mutex headers, though the flat implementation itself is unsynchronized.

## Integration Points
Byte maps can support allocator region/class metadata in configurations where a flat in-memory table is acceptable.

## Risks
The map is fixed-size and non-thread-safe by itself. `set` only supports first assignment unless the caller clears the map.

## Test/Build Signals
Successful compilation and allocator tests using the map indicate index bounds, zero initialization, and metadata lookup behavior are sufficient for the selected configuration.
