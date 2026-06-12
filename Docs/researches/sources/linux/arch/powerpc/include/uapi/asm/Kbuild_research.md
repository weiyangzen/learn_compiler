# Research: sources/linux/arch/powerpc/include/uapi/asm/Kbuild

## Purpose
Lists the PowerPC UAPI headers that are generated during the build so exported syscall-number headers are created before userspace-facing include installation.

## Important APIs/Data Structures
- The file surface is mostly compile-time constants and include relationships rather than callable APIs.

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Dependencies are light; the file mostly contributes local declarations or generated-header directives.

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Dependencies are intentionally minimal to keep UAPI stable.

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
