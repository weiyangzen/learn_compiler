# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/CFString.h

## Purpose
`CFString.h` declares a `CFStringRef` ownership wrapper with convenience conversion APIs for UTF-8 strings and filesystem path representations.

## Important APIs and Data Structures
- `CFString` inherits from `CFReleaser<CFStringRef>`.
- Constructors support wrapping an existing `CFStringRef` or creating from `const char *` plus `CFStringEncoding`.
- Setters normalize filesystem paths and CoreFoundation string/URL objects.
- Accessors convert to UTF-8, filesystem representation, or length.
- Static helper functions perform conversions without requiring a wrapper instance.

## Control Flow
The header exposes instance methods that operate on the owned `CFStringRef` and static methods that operate on explicit `CFStringRef` parameters. Ownership is inherited from `CFReleaser`.

## Dependencies
The header includes `CFUtils.h` for CoreFoundation and RAII support, plus `<iosfwd>`.

## Integration Points
The wrapper is used by `CFBundle` and can support any debugserver code bridging Darwin CoreFoundation strings to C++ strings or filesystem paths.

## Risks
- Public inheritance from `CFReleaser` exposes raw ownership operations to all callers.
- Returned `const char *` values from conversion methods depend on caller-provided `std::string` storage lifetime.
- The header includes `<iosfwd>` but uses `std::string` in signatures; it relies on transitive declaration/definition availability.

## Test and Build Signals
Build tests should include this header independently to catch missing string declarations. Runtime tests should cover conversion success/failure and ownership behavior through copy, reset, and destruction.
