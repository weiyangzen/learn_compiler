# Research: sources/linux/include/uapi/linux/auto_fs4.h

## Purpose
`auto_fs4.h` is a compatibility include for autofs version 4 userspace source that now aliases to the common autofs UAPI definitions.

## Important APIs/Data Structures
The file only includes `linux/auto_fs.h` and adds include guards. All effective structures, packet types, versions, and ioctls come from `auto_fs.h`.

## Control Flow
Userspace including `auto_fs4.h` receives the same definitions as `auto_fs.h`, preserving source compatibility for older automount code.

## Dependencies
Its sole dependency is `linux/auto_fs.h`.

## Integration Points
It integrates older autofs v4-oriented code with the unified autofs protocol header.

## Risks
The main risk is assuming this header provides a distinct v4 ABI. It is a wrapper, so behavior follows `auto_fs.h`.

## Test/Build Signals
Signals include compile tests for legacy code that includes `auto_fs4.h` and comparison checks that expected autofs symbols are available.
