# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_rawprofile.h

## Purpose
Declares raw-profile serialization for MemProf. It is the public private-header interface between allocator dumping and the binary profile writer.

## Important APIs/Data Structures
The important API is `SerializeToRawProfile(MIBMapTy &MIBMap, ArrayRef<LoadedModule> Modules, char *&Buffer)`, returning the serialized byte count and filling an allocated buffer pointer.

## Control Flow
The control-flow contract is that callers finish aggregating MIB data, gather loaded modules, call serialization once for a dump, then write the buffer to the report file. Serialization may consume map entries and histogram storage.

## Dependencies
Depends on `memprof_mibmap.h`, sanitizer array references, and loaded module types. The detailed schema lives in the implementation and `profile/MemProfData.inc`.

## Integration Points
Integrates allocator profile output with external raw-profile consumers. It isolates binary format generation from allocation/deallocation logic.

## Risks
Risks include unclear ownership of the returned buffer and destructive map behavior not obvious from the signature. Callers must hold appropriate allocator/profile locks while serializing.

## Test/Build Signals
Build signals are linkage with `memprof_rawprofile.cpp`. Tests should call through allocator dump paths and validate nonzero buffer size and parseable raw profiles.

## Additional Notes
Additional notes: The caller receives ownership of a buffer allocated by the internal allocator and a byte count suitable for direct report-file writing. Since the function takes `MIBMapTy &`, not a const reference, callers should treat serialization as a mutating finalization step.
