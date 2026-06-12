# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/MinidumpTypes.h

## Purpose
Declares minidump helper structures and parsing primitives shared by the parser, process, and register-context code.

## Important APIs/data structures
- Re-exports `llvm::minidump` names inside `lldb_private::minidump`.
- `CvSignature` identifies PDB70 and Breakpad ELF build-id CodeView records.
- `MinidumpMiscInfoFlags` marks valid misc-info fields.
- `consumeObject<T>` safely consumes a typed object from a byte `ArrayRef` when enough data is available.
- `MinidumpMemoryDescriptor64`, `MinidumpMiscInfo`, and `LinuxProcStatus` model dump-specific records.

## Control flow
The header provides fixed-layout structures for reinterpret-cast parsing and helper APIs that consume byte buffers incrementally. Parser code calls these helpers when decoding streams and context records.

## Dependencies
Depends on LLDB `Status`, LLVM ADT/bitmask utilities, BinaryFormat Minidump definitions, endian wrappers, and UTF conversion support.

## Integration points
Included by nearly every minidump plugin source. Register-context files use `consumeObject` and minidump stream definitions; parser/process files use misc-info and Linux status helpers.

## Risks
Struct layouts must match minidump producer formats exactly. The static assertions help for fixed sizes, but changes to packing or field types would break binary parsing. `consumeObject` returns pointers into the original buffer, so lifetime and alignment assumptions matter.

## Test/build signals
Compilation validates layout assertions. Unit or plugin tests should parse known byte fixtures for MiscInfo, LinuxProcStatus, CodeView UUIDs, and memory descriptors.
