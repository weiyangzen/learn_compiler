# Research: sources/linux/init/version-timestamp.c

## Purpose
`version-timestamp.c` materializes the final build-time UTS namespace values and Linux banner string. It is included by `version.c` so the weak preliminary definitions can be replaced at the final build step.

## Important APIs/Data Structures
It defines `struct uts_namespace init_uts_ns` with `NS_COMMON_INIT(init_uts_ns)`, `UTS_SYSNAME`, `UTS_NODENAME`, `UTS_RELEASE`, `UTS_VERSION`, `UTS_MACHINE`, `UTS_DOMAINNAME`, and `init_user_ns`. It also defines `const char linux_banner[]` with release, compile user/host, compiler, and version timestamp.

## Control Flow
There is no runtime control flow. The compiler emits initialized global data that `start_kernel()` later prints and namespace code exports.

## Dependencies
The file depends on generated headers `compile.h` and `utsrelease.h`, UTS namespace definitions, refcount/proc namespace support, and `init_user_ns`.

## Integration Points
`version.c` includes this file after weak declarations, allowing final build metadata to override weak placeholders. `start_kernel()` prints `linux_banner`, and UTS/proc namespace users observe `init_uts_ns`.

## Risks
The comment warns that the strings are fixed and should not be casually changed. Any mismatch between generated build headers and this initializer can break release reporting or namespace defaults. Because this file is included into another C file, duplicate inclusion or independent compilation would be wrong.

## Test/Build Signals
Successful generation of `generated/compile.h` and `generated/utsrelease.h` is required. Boot logs beginning with `Linux version ...` validate that `linux_banner` was linked.
