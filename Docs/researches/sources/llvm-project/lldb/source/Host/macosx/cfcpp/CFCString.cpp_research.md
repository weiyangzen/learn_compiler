# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCString.cpp

## Purpose
Implements `CFCString`, a CoreFoundation string RAII wrapper with conversion helpers for UTF-8, filesystem paths, and tilde expansion.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFStringRef>`.
- Constructors accept `CFStringRef` or C strings with a specified encoding.
- `UTF8`, `FileSystemRepresentation`, `SetFileSystemRepresentation`, and `SetFileSystemRepresentationAndExpandTilde` convert between CF strings and C++ strings.
- `ExpandTildeInPath` uses `glob` tilde expansion.

## Control Flow
C-string construction creates a CFString from bytes. UTF-8 conversion first tries direct pointer access, then allocates a buffer sized by CoreFoundation's maximum expansion. Filesystem conversion similarly asks CoreFoundation for representation bytes. Tilde expansion calls `glob`, uses the first expanded path, and then stores it as a CF string.

## Dependencies
Depends on `CFCString.h`, CoreFoundation string APIs, `<glob.h>`, and `<string>`.

## Integration Points
Used by bundle, array, dictionary, and macOS host Objective-C++ code whenever paths or strings cross between C++ and CoreFoundation APIs.

## Risks
Conversion can fail for invalid encodings or insufficient buffers. `glob` behavior for tilde expansion is platform-specific and may return the input on failure. Returned `const char *` pointers refer to caller-provided `std::string` storage.

## Test/Build Signals
Tests should cover UTF-8 conversion, filesystem representation round trips, non-ASCII paths, invalid/null input, and tilde expansion outcomes on macOS.
