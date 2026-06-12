# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/CFBundle.h

## Purpose
`CFBundle.h` declares a CoreFoundation RAII wrapper for `CFBundleRef`, with helper methods for setting a bundle path and querying bundle metadata.

## Important APIs and Data Structures
- `CFBundle` inherits from `CFReleaser<CFBundleRef>`.
- Constructor accepts an optional bundle path.
- Copy constructor, assignment operator, and virtual destructor are declared.
- `SetPath()` replaces the wrapped bundle.
- `GetIdentifier()` returns a non-owned bundle identifier.
- `CopyExecutableURL()` returns a copied executable URL.
- `m_bundle_url` keeps the `CFURLRef` backing the bundle path alive.

## Control Flow
The header defines the ownership shape. The implementation uses `CFString` to convert filesystem paths, then stores both the URL and bundle in `CFReleaser` wrappers.

## Dependencies
The header includes `CFUtils.h`, which provides `CFReleaser` and includes CoreFoundation.

## Integration Points
It is a Darwin-specific utility that can support app bundle launch and metadata workflows in debugserver.

## Risks
- Because it publicly inherits from `CFReleaser`, callers can directly call ownership operations such as `reset()` and `release()`.
- Copy and assignment semantics rely on `CFReleaser` correctness and the implementation's assignment behavior.
- `CopyExecutableURL()` naming correctly indicates ownership, but raw CoreFoundation ownership still requires disciplined callers.

## Test and Build Signals
Compile coverage should include inclusion on macOS with CoreFoundation. Runtime tests should validate lifecycle under construction, copy, reset, path replacement, and executable URL retrieval.
