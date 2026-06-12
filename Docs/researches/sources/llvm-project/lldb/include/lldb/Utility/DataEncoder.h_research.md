# Research: sources/llvm-project/lldb/include/lldb/Utility/DataEncoder.h

## Purpose

`DataEncoder.h` declares a byte-order-aware binary encoder for patching existing bytes or constructing a new heap buffer by appending encoded values.

## Important APIs and Data Structures

- `DataEncoder` owns a `std::shared_ptr<DataBufferHeap>`, byte order, and address byte size.
- Constructors create an empty host-order encoder, copy caller data into owned storage, or create an empty encoder with explicit byte order/address size.
- Patch APIs include `PutUnsigned()`, `PutU8()`, `PutU16()`, `PutU32()`, `PutU64()`, `PutData()`, `PutAddress()`, and `PutCString()`.
- Append APIs include `AppendU8()`, `AppendU16()`, `AppendU32()`, `AppendU64()`, `AppendAddress()`, `AppendData()`, and `AppendCString()`.
- Accessors include `GetDataBuffer()`, `GetData()`, `GetByteSize()`, `GetByteOrder()`, and `GetAddressByteSize()`.

## Control Flow

Patch methods validate that the requested byte range exists, encode values using the configured byte order, and return the next offset or `UINT32_MAX` on failure. Append methods grow the owned heap buffer and encode values at the end. Address encoding uses the configured address byte size.

## Dependencies

The header depends on LLDB byte-order/address types, `DataBufferHeap`, LLVM `ArrayRef`/`StringRef`, fixed-width integers, and standard shared pointers.

## Integration Points

It is used when LLDB needs to construct protocol packets, object/debug data fragments, memory writes, or any binary payload that must honor target byte order and pointer size.

## Risks

Patch methods do not grow the buffer, so callers must distinguish patching from appending. Wrong byte order or address size produces invalid target data. `UINT32_MAX` is an error sentinel and must not be treated as a valid offset.

## Test/Build Signals

Signals include endian-correct integer encoding, address-size-specific output, patch failure on insufficient space, C-string null termination, append growth, and stable access to the final `DataBufferHeap`.
