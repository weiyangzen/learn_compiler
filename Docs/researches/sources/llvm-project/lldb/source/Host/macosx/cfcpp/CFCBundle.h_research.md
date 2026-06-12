# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCBundle.h

## Purpose
Declares `CFCBundle`, the LLDB CoreFoundation C++ wrapper for `CFBundleRef`.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFBundleRef>` for retain/release management.
- Constructors accept `const char *` paths and `CFURLRef` URLs.
- Public methods set/read bundle paths, read identifiers, get info-dictionary values, and copy executable URLs.

## Control Flow
The header defines the ownership shape and API contract; implementation performs CoreFoundation calls in the companion `.cpp`.

## Dependencies
Depends on `CFCReleaser.h` and CoreFoundation declarations available through that include.

## Integration Points
Included by macOS host launch and bundle-resolution code, and by `CoreFoundationCPP.h` umbrella consumers.

## Risks
The class exposes raw CoreFoundation refs, so callers must know whether they own returned values. Header users are tied to CoreFoundation and therefore Apple builds.

## Test/Build Signals
Compilation requires CoreFoundation headers. API tests should pair with `CFCBundle.cpp` coverage for path and executable resolution.
