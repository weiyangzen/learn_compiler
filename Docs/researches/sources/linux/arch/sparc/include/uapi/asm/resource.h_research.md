# Research: sources/linux/arch/sparc/include/uapi/asm/resource.h

## Purpose
Overrides SPARC resource-limit numbering and 32-bit infinity semantics before importing generic resource definitions.

## Important APIs/Data Structures
- `RLIMIT_NOFILE` and `RLIMIT_NPROC` are assigned SPARC/Linux-specific positions.
- Non-64-bit builds define `RLIM_INFINITY` as `0x7fffffff` for compatibility.

## Control Flow
Preprocessor-only ABI definition.

## Dependencies
Depends on `<asm-generic/resource.h>`.

## Integration Points
Used by libc and kernel resource-limit syscalls on SPARC.

## Risks
Resource-limit numbering is part of the user ABI. The comment explicitly notes the arch-specific ordering, so generic assumptions are unsafe.

## Test/Build Signals
Build signal is userspace/kernel agreement on limit constants.
