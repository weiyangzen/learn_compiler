# Research: sources/linux/arch/loongarch/include/asm/set_memory.h

## Purpose
Declares the architecture hooks for changing kernel mapping permissions and cacheability on existing pages.

## Important APIs/Data Structures
Key types: `page`. Key entry points: `set_memory_x`, `set_memory_nx`, `set_memory_ro`, `set_memory_rw`, `kernel_page_present`, `set_direct_map_default_noflush`, `set_direct_map_invalid_noflush`, `set_direct_map_valid_noflush`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `set_memory_x`, `set_memory_nx`, `set_memory_ro`, `set_memory_rw`, `kernel_page_present`, `set_direct_map_default_noflush`, `set_direct_map_invalid_noflush`, `set_direct_map_valid_noflush`.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
