# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/BSD-Archive/ObjectContainerBSDArchive.h

## Purpose
This header declares the BSD archive object-container plugin and its cached archive/member data model.

## Important APIs/data structures
The public API includes plugin lifecycle functions, `CreateInstance`, `GetModuleSpecifications`, `MagicBytesMatch`, `ParseHeader`, `GetNumObjects`, and `GetObjectFile`. Important nested types are `Object`, `Archive`, `ArchiveSP`, `Archive::Map`, and `ObjectNameToIndexMap`. `ArchiveType` distinguishes invalid, normal archive, and thin archive formats.

## Control flow
The class is constructed with module/file/data context and archive type. `ParseHeader` populates or attaches an `Archive`. Member lookup flows through `Archive::FindObject`, which can disambiguate duplicate names by object modification time.

## Dependencies
The header depends on LLDB `ObjectContainer`, `ModuleSpec`, `UniqueCStringMap`, `ArchSpec`, `DataExtractor`, `FileSpec`, and LLVM `Archive`, path, and chrono support.

## Integration points
It defines the interface consumed by LLDB's object-container plugin manager and object-file discovery pipeline. The archive cache allows multiple modules from one archive to share parsed member metadata and backing data.

## Risks
The cache is global and protected by a recursive mutex, so correctness depends on consistent locking and stale-entry eviction. `Object` stores 32-bit sizes/modification times, which may constrain very large or unusual archives.

## Test/build signals
Compilation verifies this contract against the implementation. Functional tests should verify member counting, object lookup, module-spec emission, thin archive paths, and reuse of cached archive metadata.
