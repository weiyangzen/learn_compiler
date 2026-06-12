# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/CFUtils.h

## Purpose
`CFUtils.h` provides `CFReleaser<T>`, a simple RAII template for CoreFoundation object pointers. It retains on copy and releases owned objects on reset or destruction.

## Important APIs and Data Structures
- `CFReleaser<T>` stores one CoreFoundation pointer `_ptr`.
- Constructor optionally takes ownership of an existing pointer.
- Copy constructor copies the pointer and retains it.
- Destructor releases owned state via `reset()`.
- `operator=` replaces ownership with another wrapper's pointer and retains it.
- `ptr_address()` exposes the address for APIs that fill an out pointer.
- `get()`, `reset()`, and `release()` provide raw pointer access, replacement, and ownership release.

## Control Flow
Construction stores the pointer directly. Copy construction retains non-null pointers. `reset()` releases the old pointer when the replacement differs. `release()` returns the pointer and clears ownership without `CFRelease`.

## Dependencies
The header includes `<CoreFoundation/CoreFoundation.h>` and is macOS-specific.

## Integration Points
`CFBundle` and `CFString` inherit from `CFReleaser` to manage `CFBundleRef`, `CFURLRef`, and `CFStringRef` values. Any debugserver CoreFoundation wrapper can reuse the template.

## Risks
- `operator=` has no `return *this;`, despite returning `CFReleaser &`; this is undefined behavior if the returned reference is used.
- The assignment self-check uses `copy != *this`, but no comparison operator is defined for `CFReleaser`, so template instantiation may fail unless an applicable conversion/comparison exists elsewhere.
- `ptr_address()` can let external APIs overwrite `_ptr` without first releasing the old value.
- Ownership convention is manual: the constructor assumes the passed pointer is already owned or should be released later.

## Test and Build Signals
Compile tests should instantiate assignment for representative CoreFoundation types to catch the missing return and comparison issue. Runtime tests should verify retain/release counts across construction, copy, reset, release, and destruction.
