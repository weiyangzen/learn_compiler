# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Big-Archive/ObjectContainerBigArchive.h

## Purpose
This header declares the intended interface and data model for an AIX Big Archive object-container reader.

## Important APIs/data structures
`ObjectContainerBigArchive` derives from `ObjectContainer` and declares plugin lifecycle functions, creation, module-spec discovery, header parsing, object counting, and member object extraction. Nested `Object` records include archive name, modification time, UID/GID, mode, size, file offset, and file size. Nested `Archive` stores architecture, modification time, file offset, object vector, and backing `DataExtractor`.

## Control flow
The intended flow mirrors other object containers: construct from file data, parse archive metadata into `Archive`, then map module object names to member object files. The implementation currently does not fulfill that flow.

## Dependencies
The header depends on LLDB `ObjectContainer`, `ArchSpec`, `DataExtractor`, and `FileSpec`.

## Integration points
It is meant to integrate with LLDB's object-container plugin manager and object-file plugin dispatch for AIX Big Archive members.

## Risks
The declared `Object::Extract` and `Dump` APIs are not implemented in the corresponding source file, signaling incomplete functionality. Any future implementation must validate AIX decimal/offset fields carefully and preserve archive data against file changes.

## Test/build signals
Compilation validates only declarations and stub usage. Real test signals require Big Archive fixtures with multiple members, architecture detection, object-file extraction, and module-spec enumeration.
