# Research: sources/linux/arch/xtensa/include/uapi/asm/Kbuild

## Purpose
- Describes which Xtensa UAPI headers are generated versus taken generically when exporting userspace headers.

## Important APIs/Data Structures
- `generated-y += unistd_32.h` and `generic-y += ucontext.h`.

## Control Flow
- Kbuild uses this manifest to decide that the syscall-number header must be generated, while `ucontext.h` should be borrowed from the generic UAPI set.

## Dependencies
- Depends on the kernel UAPI header-export build system.

## Integration Points
- Sits on the header-install path for libc, toolchains, and any userspace build that consumes exported Xtensa kernel headers.

## Risks
- Header-export metadata mistakes cause userspace ABI drift even when in-kernel builds still succeed.

## Test/Build Signals
- Build signal is correct `headers_install` output for Xtensa.
