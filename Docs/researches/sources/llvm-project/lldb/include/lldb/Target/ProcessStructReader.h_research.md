# Research: sources/llvm-project/lldb/include/lldb/Target/ProcessStructReader.h

## Purpose
`ProcessStructReader.h` defines a small helper for reading a typed structure from inferior process memory and extracting named scalar fields from the captured bytes. It is intended for simple process-memory structure inspection where LLDB has a `CompilerType` describing the struct layout.

## Important APIs/Data Structures
`ProcessStructReader` stores a `llvm::StringMap<FieldImpl>` mapping field names to type, byte offset, and byte size. It also stores a `DataExtractor`, byte order, and address byte size derived from the `Process`.

The constructor accepts `Process *process`, a base load address, and a `CompilerType struct_type`. It enumerates the structure fields, rejects bitfields and fields larger than 8 bytes, computes byte offsets from bit offsets, reads the entire structure with `Process::ReadMemoryFromInferior`, and initializes `m_data`.

`GetField<RetType>(llvm::StringRef name, RetType fail_value)` looks up a field, validates destination size and bounds, and returns `DataExtractor::GetMaxU64` cast to the requested return type.

## Control Flow
Construction is fail-soft. Any missing process, invalid base address, bitfield, unsupported field size, failed type-size query, or memory read error leaves the reader partially or effectively empty. Field access then returns caller-supplied defaults when the requested field is absent or unusable.

## Dependencies
The helper depends on `CompilerType` for struct introspection, `Process` for byte order, pointer size, and inferior memory access, `DataBufferHeap` and `DataExtractor` for local byte storage, `Status` for memory errors, and `LLDBLog::Target` logging for type-size failures.

## Integration Points
This class integrates with target runtime or plugin code that needs to decode simple inferior-side runtime structs without writing bespoke offset code. Because it uses `Process::ReadMemoryFromInferior`, it intentionally bypasses higher-level cache/breakpoint read behavior in favor of raw target memory.

## Risks
The reader does not support bitfields, fields wider than 64 bits, partial reads, nested structured access, signed interpretation beyond caller casting, or explicit validity reporting. A constructor failure is not externally distinguishable except through fields returning default values.

Because field names come from debug/type information, stale or mismatched `CompilerType` layout can produce plausible but wrong values. It also reads the whole struct at once, which can fail when a structure crosses unreadable memory boundaries.

## Test/Build Signals
Compile coverage should include code that instantiates the templated `GetField` with integer and pointer-sized types. Behavioral tests should cover valid fields, missing fields, invalid base addresses, bitfield rejection, oversized field rejection, endian-sensitive extraction, and memory-read failure returning defaults.
