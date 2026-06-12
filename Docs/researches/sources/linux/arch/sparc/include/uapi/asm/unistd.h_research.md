# Research: sources/linux/arch/sparc/include/uapi/asm/unistd.h

## Purpose
Selects SPARC 32-bit or 64-bit syscall-number tables and exports an architecture-specific kernel feature bit.

## Important APIs/Data Structures
- Defines `__32bit_syscall_numbers__` for non-`__arch64__` builds.
- Includes `<asm/unistd_64.h>` or `<asm/unistd_32.h>` depending on ABI.
- `KERN_FEATURE_MIXED_MODE_STACK` advertises a SPARC kernel feature bit.

## Control Flow
Preprocessor selection chooses the correct generated syscall-number header for the compilation target.

## Dependencies
Depends on generated `unistd_32.h`/`unistd_64.h`, whose production is signaled by the local `Kbuild` file.

## Integration Points
Referenced by syscall classification code such as `audit.c` and `compat_audit.c`, libc syscall wrappers, and any code needing the SPARC syscall namespace.

## Risks
Syscall numbering is core ABI. The ABI-width selection must match the actual userspace target, and generated headers must stay synchronized with syscall tables.

## Test/Build Signals
Build signal is successful inclusion of generated unistd headers and correct compile-time syscall constants.
