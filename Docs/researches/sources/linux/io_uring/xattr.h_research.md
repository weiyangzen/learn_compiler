# Research: sources/linux/io_uring/xattr.h

## Purpose
Declares io_uring extended attribute operation hooks and cleanup.

## Important APIs/Data Structures
Exports cleanup plus prep/issue pairs for `fsetxattr`, `setxattr`, `fgetxattr`, and `getxattr`. No structures are defined in the header.

## Control Flow
Dispatch calls prep to import names/values/path state, issue to call VFS xattr helpers, and cleanup to release imported resources if the request is canceled or fails after allocation.

## Dependencies
Relies on core io_uring request and SQE types.

## Integration Points
Used by operation definition and cleanup tables for xattr opcodes.

## Risks
Missing cleanup wiring can leak imported xattr names, values, or delayed filenames. Prototype drift breaks operation dispatch.

## Test/Build Signals
Build signal is declaration/definition consistency. Runtime signals include all four xattr operation variants and cancellation cleanup.
