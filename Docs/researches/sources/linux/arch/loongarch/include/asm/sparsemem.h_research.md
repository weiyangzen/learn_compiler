# Research: sources/linux/arch/loongarch/include/asm/sparsemem.h

## Purpose
Describes LoongArch sparse memory section sizing so generic sparsemem code can derive PFN-to-section mapping correctly.

## Important APIs/Data Structures
Key types: `page`. Notable macros/constants: `_LOONGARCH_SPARSEMEM_H`, `SECTION_SIZE_BITS`, `MAX_PHYSMEM_BITS`, `VMEMMAP_SIZE`, `INIT_MEMBLOCK_RESERVED_REGIONS`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function. Behavior changes materially under configuration guards such as `CONFIG_SPARSEMEM`, `CONFIG_SPARSEMEM_VMEMMAP`.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax. Important configuration gates are `CONFIG_SPARSEMEM`, `CONFIG_SPARSEMEM_VMEMMAP`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SPARSEMEM`, `CONFIG_SPARSEMEM_VMEMMAP`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
