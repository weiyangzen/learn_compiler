# Research: sources/linux/tools/include/nolibc/arch-sparc.h

## Purpose

`arch-sparc.h` implements nolibc syscall and startup support for both 32-bit and 64-bit SPARC. It also handles SPARC-specific `fork()` and `vfork()` return conventions.

## Important APIs and Data Structures

The main APIs are `__nolibc_syscall0()` through `__nolibc_syscall6()`, `_NOLIBC_SYSCALL`, the weak `_start()` entry, and SPARC overrides `_sys_fork()` and `_sys_vfork()`. The syscall number is passed in `g1`, arguments in `o0` through `o5`, and the carry bit drives errno-style negation.

## Control Flow

The syscall macro emits a trap instruction, branches on carry-set, and negates `o0` on error so generic nolibc wrappers can use the normal negative-errno path. Startup adjusts `%sp` for the register window save area, with an extra SPARC64 stack bias, then branches to `_start_c()`. The fork helpers compare the raw return with the parent's pid to convert the child return to zero.

## Dependencies

The file includes `<linux/unistd.h>` for `__NR_fork` and `__NR_vfork`, plus `compiler.h` and `crt.h` for runtime attributes and `_start_c()`.

## Integration Points

`arch.h` selects this header on `__sparc__`. Generic wrappers in `sys.h` use the syscall macros, while SPARC-specific `_sys_fork` and `_sys_vfork` are exposed through macro aliases for generic process code.

## Risks

Trap numbers, condition-code branches, and SPARC64 stack bias are architecture-sensitive. The fork fixup depends on `getpid()` being available and on the kernel returning the parent pid in the child as documented for this ABI.

## Test and Build Signals

Signals include SPARC and SPARC64 nolibc builds, syscall failure tests that exercise carry-bit negation, process tests for `fork()` and `vfork()`, and startup tests confirming `_start_c()` receives the right stack address.
