# Research: sources/linux/arch/sparc/include/uapi/asm/mman.h

## Purpose
Defines SPARC-specific memory-mapping and mlock flags on top of the generic `mman` ABI.

## Important APIs/Data Structures
- `PROT_ADI` enables Application Data Integrity on mappings.
- `MAP_RENAME`, `MAP_NORESERVE`, `MAP_INHERIT`, `MAP_LOCKED`, `_MAP_NEW`, `MAP_GROWSDOWN`, `MAP_DENYWRITE`, and `MAP_EXECUTABLE` define SPARC/SunOS-visible mmap flags.
- `MCL_CURRENT`, `MCL_FUTURE`, and `MCL_ONFAULT` define mlock behavior.

## Control Flow
User programs pass these flags into `mmap(2)` and `mlockall(2)`; the kernel interprets them while generic code handles the common path. `PROT_ADI` is the SPARC-specific addition tied to memory tagging.

## Dependencies
Depends on `<asm-generic/mman-common.h>`.

## Integration Points
Connects directly to SPARC VM code and to ADI support discovered in `adi_64.c` and published to user space via auxv.

## Risks
ABI-visible flag values must stay stable. The presence of SunOS compatibility names and `_MAP_NEW` means old and new userlands may depend on exact numeric behavior.

## Test/Build Signals
Build signal is successful inclusion by libc/kernel headers. Runtime validation is correct interpretation of SPARC mmap/mlock flags.
