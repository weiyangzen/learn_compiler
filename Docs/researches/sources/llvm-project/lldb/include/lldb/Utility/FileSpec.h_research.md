# Research: sources/llvm-project/lldb/include/lldb/Utility/FileSpec.h

## Purpose
`FileSpec` is LLDB's path representation. It splits paths into directory and filename components, tracks path style, caches absolute-ness, supports comparison/matching, and offers conversion to strings and JSON.

## Important APIs/Data Structures
The class stores `ConstString m_directory`, `ConstString m_filename`, `llvm::sys::path::Style m_style`, and an `Absolute` cache state. APIs include component setters/getters, `Compare`, `Equal`, `Match`, `GuessPathStyle`, `IsCaseSensitive`, `Dump`, `ToJSON`, `IsSourceImplementationFile`, `IsRelative`, `IsAbsolute`, `MakeAbsolute`, `GetPath`, `GetFileNameExtension`, `MemorySize`, `SetFile`, `CopyByAppendingPathComponent`, `CopyByRemovingLastPathComponent`, path prepend/append/remove helpers, and `GetComponents`. LLVM formatting and `DenseMapInfo` specializations are declared for integration.

## Control Flow
Construction or `SetFile` parses an input path according to an explicit, guessed, native, or triple-derived style. Mutating path components calls `PathWasModified` so later absolute checks recalculate. Comparisons can be full-path or filename-only, and matching supports partial file specifications for source lookup.

## Dependencies
The header depends on LLDB `ConstString`, LLVM `StringRef`, `FileSystem`, `Path`, `JSON`, `FormatVariadic`, and forward declarations for `Stream`, `Triple`, `raw_ostream`, and `SmallVectorImpl`.

## Integration Points
`FileSpec` appears throughout LLDB for modules, source files, executable paths, diagnostics directories, process launch data, support files, and path remapping. DenseMap and format-provider hooks make it usable in LLVM containers and formatted diagnostics.

## Risks
Path-style confusion is the key risk, especially Windows paths on non-Windows hosts or case-sensitive comparisons on case-insensitive styles. Cached absolute state must be invalidated after mutations. Matching semantics can be surprising when partial paths are accepted.

## Test/Build Signals
Tests should cover POSIX and Windows parsing, relative/absolute detection, path append/remove operations, JSON/dump output, equality ordering, DenseMap use, and source-file matching. Build failures here are high impact because `FileSpec` is widely included.
