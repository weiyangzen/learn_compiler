# Research: sources/linux/include/linux/vfs.h

## Purpose
Provides a thin VFS include wrapper for filesystem statfs declarations. It exists to expose `linux/statfs.h` through the historical `linux/vfs.h` include path.

## Important APIs/Data Structures
This header defines no local APIs; it re-exports definitions from `linux/statfs.h` to callers that include `linux/vfs.h`.

## Control Flow
There is no runtime flow. The preprocessor includes the statfs definitions and the include guard prevents repeated inclusion.

## Dependencies
Depends solely on `linux/statfs.h`, which contains the actual VFS statfs structures and helpers.

## Integration Points
Used by code that still includes `linux/vfs.h` for statfs-related VFS definitions. It preserves source compatibility while the real definitions live elsewhere.

## Risks
Adding unrelated VFS declarations here would increase include coupling. Removing the wrapper would break legacy includes. Any statfs ABI or build issue originates in `linux/statfs.h`, not this wrapper.

## Test/Build Signals
Build validation is compiling existing filesystem and driver code that includes `linux/vfs.h`. Runtime behavior is covered by statfs filesystem tests, not by this wrapper directly.
