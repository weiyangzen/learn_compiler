# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Mach-O-Fileset/ObjectContainerMachOFileset.h

## Purpose
This header declares the Mach-O fileset object-container plugin.

## Important APIs/data structures
The public surface includes plugin lifecycle methods, file-backed `CreateInstance`, memory-backed `CreateMemoryInstance`, `GetModuleSpecifications`, `MagicBytesMatch`, `ParseHeader`, `GetNumObjects`, `GetObjectFile`, and `FindEntry`. The `Entry` struct records `vmaddr`, `fileoff`, and string `id`.

## Control flow
Clients create a container through plugin callbacks, then `ParseHeader` fills `m_entries`. Later calls use `FindEntry` and module object names to select an entry for object-file discovery.

## Dependencies
The header depends on LLDB `SafeMachO`, `ObjectContainer`, `FileSpec`, process weak pointers, writable buffers, and standard vectors/strings through included LLDB headers.

## Integration points
It is used by LLDB's object-container plugin manager and supports both on-disk filesets and filesets discovered in process memory.

## Risks
The in-memory constructor stores a weak process pointer and a fixed header address; stale process lifetime or changed mappings can invalidate later reads. Entry lookup is linear and ID-based, which is fine for typical counts but depends on unique entry IDs.

## Test/build signals
Compilation checks plugin callback signatures. Tests should validate `MagicBytesMatch`, entry counting, object-name selection, and both file and memory creation modes.
