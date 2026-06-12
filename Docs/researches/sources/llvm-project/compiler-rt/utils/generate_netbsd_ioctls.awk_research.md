# Research: sources/llvm-project/compiler-rt/utils/generate_netbsd_ioctls.awk

## Purpose
Generates NetBSD ioctl sanitizer metadata from ioctl macro definitions.

## Important APIs/Data Structures
Uses AWK arrays for known entries, names, modes, types, and source filenames; functions `usage`, `pcmd`, `get_type`, and `add_compat`; environment variables `CLANGFORMAT` and `ROOTDIR`.

## Control Flow
BEGIN validates invocation and setup, matching rules scan `_IO`, `_IOR`, `_IOW`, and `_IOWR` definitions while skipping known exceptions, and END emits generated code through an optional clang-format pipe.

## Dependencies
Depends on AWK, NetBSD header macro shapes, shell commands, clang-format when configured, and sanitizer ioctl table conventions.

## Integration Points
Bridges NetBSD OS header definitions into compiler-rt sanitizer runtime support.

## Risks
Regex parsing and many explicit exceptions make it sensitive to new macro forms or OS header churn.

## Test/Build Signals
Successful generation emits formatted code; unknown modes/types or unrecognized entries abort with diagnostics.
