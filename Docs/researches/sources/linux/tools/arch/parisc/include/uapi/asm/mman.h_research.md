# Research: sources/linux/tools/arch/parisc/include/uapi/asm/mman.h

## Purpose
This tools UAPI header provides PA-RISC mmap, protection, and madvise constants for perf and shared tools code.

## Important APIs/Data Structures
- Defines `MADV_*` values including fork/dump/hugepage/mergeable and hardware poison/offline constants.
- Defines PA-RISC-specific `MAP_*` values such as `MAP_FIXED = 0x04`, `MAP_ANONYMOUS = 0x10`, `MAP_DENYWRITE = 0x0800`, `MAP_GROWSDOWN = 0x8000`, and others.
- Defines `PROT_READ`, `PROT_WRITE`, `PROT_EXEC`, `PROT_SEM`, `PROT_GROWSDOWN`, and `PROT_GROWSUP`.
- Provides `MAP_32BIT` and `MAP_UNINITIALIZED` as `0` compatibility definitions.

## Control Flow
There is no runtime flow; this is a constants-only header.

## Dependencies
The header is self-contained.

## Integration Points
Perf mmap flag decoding and cross-architecture tools code include this to obtain PA-RISC numeric values.

## Risks
PA-RISC flag values differ from generic architectures. The zero-valued compatibility shims must not be interpreted as real supported mmap features.

## Test/Build Signals
Successful PA-RISC tools builds and decoding checks for representative mmap/madvise flags are the expected signals.
