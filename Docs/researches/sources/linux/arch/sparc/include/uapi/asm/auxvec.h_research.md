# Research: sources/linux/arch/sparc/include/uapi/asm/auxvec.h

## Purpose
Defines SPARC-specific auxiliary vector entries exported to userspace.

## Important APIs/Data Structures
- `AT_SYSINFO_EHDR` publishes the vDSO ELF header slot.
- `AT_ADI_BLKSZ`, `AT_ADI_NBITS`, and `AT_ADI_UEONADI` describe Application Data Integrity capabilities.
- `AT_VECTOR_SIZE_ARCH` advertises four architecture-specific auxv slots.

## Control Flow
At exec time the kernel populates these auxv keys so libc and applications can discover vDSO and SPARC ADI capabilities without extra syscalls.

## Dependencies
Self-contained UAPI macro header.

## Integration Points
Pairs conceptually with ADI capability discovery in `arch/sparc/kernel/adi_64.c` and with generic exec/auxv code that emits architecture-defined entries.

## Risks
Auxv keys are ABI-visible. The explicit comment about avoiding overlaps highlights the main risk: collisions with generic `AT_*` values would break userland interpretation.

## Test/Build Signals
Build signal is exported-header inclusion. Runtime validation comes from auxv consumers observing the expected SPARC-specific entries.
