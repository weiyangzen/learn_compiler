# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/CFString.cpp

## Purpose
`CFString.cpp` implements an RAII wrapper around `CFStringRef` with helpers for creating strings from C strings and filesystem paths, extracting UTF-8 or filesystem representations, and expanding tilde paths via `glob`.

## Important APIs and Data Structures
- Constructors wrap an existing `CFStringRef` or create one from a C string and encoding.
- `SetFileSystemRepresentation()` creates a CoreFoundation string from a filesystem path.
- `SetFileSystemRepresentationFromCFType()` accepts either a `CFStringRef` or `CFURLRef` and normalizes it to a filesystem string.
- `SetFileSystemRepresentationAndExpandTilde()` expands with `GlobPath` before storing.
- `UTF8()` and `FileSystemRepresentation()` static helpers fill caller-owned `std::string` buffers and return `c_str()` pointers.
- `GetLength()` returns `CFStringGetLength`.
- `GlobPath()` uses `glob(..., GLOB_TILDE, ...)`.

## Control Flow
Setters create a new CoreFoundation object and then call `reset()` to replace ownership. Extractors compute maximum buffer sizes, resize the supplied `std::string`, ask CoreFoundation to fill it, then shrink to actual C-string length. Tilde expansion calls `glob`, stores the first path result on success, and clears the output on failure.

## Dependencies
The implementation includes `CFString.h`, `<glob.h>`, and `<string>`. CoreFoundation types and functions come through `CFUtils.h`.

## Integration Points
`CFBundle.cpp` uses this wrapper to convert bundle paths before creating `CFURLRef` values. Other Darwin code can use it to bridge between C strings, `CFURLRef`, and `CFStringRef`.

## Risks
- The custom assignment operator recursively calls itself for non-self assignment.
- `UTF8()` and `FileSystemRepresentation()` return pointers into a caller-supplied `std::string`; callers must keep that string alive and unchanged.
- `GlobPath()` only uses the first match and returns `expanded_path.c_str()` even when cleared.
- `GlobPath()` does not call `globfree` on failure, which is usually harmless but depends on `glob` behavior.

## Test and Build Signals
Tests should cover C-string construction, null and empty inputs, UTF-8 extraction, filesystem extraction, CFURL conversion, tilde expansion, failed glob expansion, and assignment operator behavior. Build signals require CoreFoundation and POSIX `glob`.
