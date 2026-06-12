# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBDataRef.h

## Purpose

`DNBDataRef.h` declares `DNBDataRef`, a non-owning byte-buffer reader used by debugserver to extract integers, pointers, strings, byte ranges, and LEB128 values with optional byte swapping.

## Important APIs and Data Structures

- `DNBDataRef::Type` enumerates dump element types: integer sizes, char, pointer, ULEB128, and SLEB128.
- `offset_t` and `addr_t` represent buffer offsets and nub addresses.
- The object stores `m_start`, `m_end`, `m_swap`, `m_ptrSize`, and optional EH pointer base addresses.
- Accessors include `Get8`, `Get16`, `Get32`, `Get64`, `GetMax32`, `GetMax64`, `GetPointer`, `GetCStr`, `GetData`, `Get_ULEB128`, `Get_SLEB128`, `Skip_LEB128`, and `Dump`.

## Control Flow

The header provides bounds helpers and mutators for buffer, swap, pointer size, and EH pointer base state. Extraction methods advance an offset pointer as they consume data. The class does not own the underlying bytes, so callers must keep the buffer alive.

## Dependencies

The header depends on `DNBDefs.h` for address types and standard C/C++ headers for fixed-width integers, strings, and C memory functions.

## Integration Points

Debugserver parsing code can use `DNBDataRef` to read structured binary data from Mach-O, unwind, protocol, or inferior-memory buffers while preserving caller-managed storage. `Dump` integrates with debugserver logging.

## Risks

Because strings are returned as pointers into the original buffer, caller lifetime handling is critical. `GetCStr` advances by `strlen` without proving a null terminator exists inside bounds. Pointer extraction requires `SetPointerSize` first and asserts otherwise.

## Test and Build Signals

Signals include correct byte-swapped and non-swapped extraction, offset advancement, bounds failures returning zero/null without advancing unexpectedly, pointer-size handling for 4- and 8-byte pointers, LEB128 decoding, and dump output through `DNBLog`.
