# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCString.h

## Purpose
Declares `CFCString`, LLDB's RAII wrapper and conversion helper for `CFStringRef`.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFStringRef>`.
- Declares constructors from CF strings and C strings, assignment, UTF-8 conversion, filesystem conversion, tilde expansion, and `GetLength`.
- Uses caller-provided `std::string` buffers for returned C-string data.

## Control Flow
The header defines conversion APIs; implementation performs CoreFoundation and `glob` work.

## Dependencies
Depends on `<iosfwd>`, `CFCReleaser.h`, CoreFoundation string types, and standard strings via implementation/header declarations.

## Integration Points
Included by most CFC wrappers and macOS host code that needs path/string bridging.

## Risks
Returned C-string pointers have buffer lifetime constraints. Encoding and filesystem representation failures must be handled by callers checking null returns.

## Test/Build Signals
CoreFoundation builds and conversion tests in `CFCString.cpp` provide coverage.
