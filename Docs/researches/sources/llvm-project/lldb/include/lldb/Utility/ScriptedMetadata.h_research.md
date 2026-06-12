# Research: sources/llvm-project/lldb/include/lldb/Utility/ScriptedMetadata.h

## Purpose
`ScriptedMetadata` stores the class name and argument dictionary needed to identify and configure scripted LLDB components, especially scripted processes.

## Important APIs/Data Structures
The class stores `std::string m_class_name` and `StructuredData::DictionarySP m_args_sp`. It provides constructors from class name/dictionary or another metadata shared pointer, boolean validity, `GetClassName`, argument access, and `GetHash`. `GetHash` combines the class name hash with a serialized dictionary representation via `StreamString`.

## Control Flow
Scripted component setup creates metadata from a class name and structured arguments. Consumers test it for validity, retrieve the class name and arguments, or compute a deterministic hash/id for metadata equivalence and caching.

## Dependencies
The header depends on `ProcessInfo`, `StreamString`, `StructuredData`, and LLVM hashing support.

## Integration Points
`ProcessInfo` can store `ScriptedMetadataSP` to mark scripted process configuration. StructuredData ties the metadata to LLDB's generic JSON-like data model, and `StreamString` provides stable text for hashing dictionary arguments.

## Risks
Hash stability depends on dictionary serialization order and representation. Empty class names make the object invalid even if arguments exist. Copying from a null metadata pointer must leave a safe empty state.

## Test/Build Signals
Tests should cover empty metadata, class-name access, dictionary retention, copy-from-shared-pointer behavior, hash changes for different arguments, and integration with scripted process launch/query metadata.
