# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCBundle.cpp

## Purpose
Implements a C++ RAII wrapper around `CFBundleRef` for common bundle operations used by macOS host code.

## Important APIs/Data Structures
- `CFCBundle` derives from `CFCReleaser<CFBundleRef>`.
- Constructors create a bundle from a filesystem path or `CFURLRef`.
- `SetPath`, `GetPath`, `GetIdentifier`, `GetValueForInfoDictionaryKey`, and `CopyExecutableURL` expose bundle metadata.

## Control Flow
`SetPath` creates a `CFCString`, then a filesystem `CFURL`, then a `CFBundle`, resetting the held reference. `GetPath` asks CoreFoundation for the bundle URL and converts it to filesystem bytes. Metadata access returns CoreFoundation values from the held bundle when valid.

## Dependencies
Depends on `CFCBundle.h`, `CFCString.h`, CoreFoundation bundle/url APIs, and `CFCReleaser` ownership semantics.

## Integration Points
Used by macOS `Host.mm` to resolve bundle directories and executable paths. It is also part of the umbrella CoreFoundation C++ helper library.

## Risks
Returned CoreFoundation values may be borrowed or copied depending on API; callers must respect ownership. Path conversion can fail for non-filesystem URLs or buffers too small for the destination.

## Test/Build Signals
macOS tests should cover valid `.app` bundles, non-bundle directories, executable URL extraction, identifier reads, and path buffer failure behavior.
