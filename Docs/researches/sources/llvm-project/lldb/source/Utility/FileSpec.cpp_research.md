# Research: sources/llvm-project/lldb/source/Utility/FileSpec.cpp

## Purpose
`FileSpec.cpp` implements LLDB's normalized file/path value type. It stores directory and filename components as `ConstString`s, handles POSIX versus Windows path styles, supports comparison and matching, and provides path manipulation utilities.

## Important APIs/data structures
The main type is `FileSpec`, with `m_directory`, `m_filename`, `m_style`, and cached absolute-path state. Key APIs include constructors, `SetFile`, `Clear`, `Compare`, `Equal`, `Match`, `GuessPathStyle`, `Dump`, `ToJSON`, setters for directory/filename, `GetPath`, `GetComponents`, `CopyByAppendingPathComponent`, `RemoveLastPathComponent`, `IsSourceImplementationFile`, `IsAbsolute`, `IsRelative`, and `MakeAbsolute`.

## Control flow
`SetFile` selects a path style, normalizes redundant dots/separators, canonicalizes Windows separators to internal forward slashes, splits the path into directory and filename, and interns both components. Output paths can be denormalized back to platform-style separators. Comparisons account for path style case sensitivity, optionally ignoring directory components when one side has no directory.

## Dependencies
The file depends on `FileSpec.h`, `RegularExpression.h`, `Stream.h`, LLVM path/filesystem/program utilities, JSON support through the header, and `llvm::Triple` for target-specific style selection.

## Integration points
`FileSpec` is used throughout LLDB for source files, object files, modules, settings, diagnostics directories, and path matching. It integrates tightly with `ConstString` for storage efficiency and with LLVM path APIs for platform syntax.

## Risks
Normalization is intentionally not full filesystem resolution, so symlinks and real paths are handled elsewhere. Windows paths are stored with forward slashes internally, so callers must request denormalization when displaying or passing native paths. Case sensitivity uses path-style assumptions and may not match every mounted filesystem.

## Test/build signals
`FileSpec.cpp` builds into `lldbUtility`. Tests should cover POSIX/Windows style parsing, UNC and drive paths, normalization, denormalized output, directory-optional matching, extension checks, absolute path caching, and component manipulation.
