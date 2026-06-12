# Research: sources/linux/include/uapi/asm-generic/ioctl.h

## Purpose
Defines generic ioctl command-number bit layout and _IO/_IOR/_IOW/_IOWR construction macros. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 34 macro definitions, including object-like constants such as `IOC_IN`, `IOC_OUT`, `IOC_INOUT`, `IOCSIZE_MASK`, `IOCSIZE_SHIFT` and function-like helpers such as `_IOC(dir,type,nr,size)`, `_IOC_TYPECHECK(t)`, `_IO(type,nr)`, `_IOR(type,nr,argtype)`, `_IOW(type,nr,argtype)`, `_IOWR(type,nr,argtype)`, `_IOR_BAD(type,nr,argtype)`, `_IOW_BAD(type,nr,argtype)`, `_IOWR_BAD(type,nr,argtype)`, `_IOC_DIR(nr)`, plus 3 more. Referenced or declared structures include none. The dominant constant prefixes are `IOC` (3), `IOCSIZE` (2).

Substantive local helper macros/constants:
- `_UAPI_ASM_GENERIC_IOCTL_H` = `(empty replacement)`
- `_IOC_NRBITS` = `8`
- `_IOC_TYPEBITS` = `8`
- `_IOC_SIZEBITS` = `14`
- `_IOC_DIRBITS` = `2`
- `_IOC_NRMASK` = `((1 << _IOC_NRBITS)-1)`
- `_IOC_TYPEMASK` = `((1 << _IOC_TYPEBITS)-1)`
- `_IOC_SIZEMASK` = `((1 << _IOC_SIZEBITS)-1)`
- `_IOC_DIRMASK` = `((1 << _IOC_DIRBITS)-1)`
- `_IOC_NRSHIFT` = `0`
- `_IOC_TYPESHIFT` = `(_IOC_NRSHIFT+_IOC_NRBITS)`
- `_IOC_SIZESHIFT` = `(_IOC_TYPESHIFT+_IOC_TYPEBITS)`
- `_IOC_DIRSHIFT` = `(_IOC_SIZESHIFT+_IOC_SIZEBITS)`
- `_IOC_NONE` = `0U`
- `_IOC_WRITE` = `1U`
- `_IOC_READ` = `2U`
- ... 18 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are none. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `ioctl.h`.
