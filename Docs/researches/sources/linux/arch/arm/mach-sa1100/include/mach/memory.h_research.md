# Research: sources/linux/arch/arm/mach-sa1100/include/mach/memory.h

## Purpose
This header documents and encodes the SA1100 memory-topology assumptions used by the ARM memory subsystem. It chooses SparseMEM geometry and defines special virtual and physical addresses used for cache flush operations.

## Important APIs/Data Structures
The important constants are `MAX_PHYSMEM_BITS`, `SECTION_SIZE_BITS`, `FLUSH_BASE_PHYS`, `FLUSH_BASE`, and `FLUSH_BASE_MINICACHE`. Together they tell the ARM memory code how to represent sparse physical banks and where platform-specific flush helpers can target zero-bank mappings.

## Control Flow
There is no runtime flow here; the effects are compile-time configuration of memory-management code. Runtime memory setup elsewhere interprets these constants when building the sparse memory map and cache maintenance paths.

## Dependencies
It depends on `linux/sizes.h` and on the wider ARM memory-management code understanding these architecture hooks. The comments make it clear that the definitions are tailored to the SA1100 bank layout rather than generic ARM behavior.

## Integration Points
This header integrates with low-level memory initialization, section sizing, and any flush logic that uses the dedicated flush base mappings. It also explains why SA1100 uses discontiguous sparse sections even though many ARM platforms do not.

## Risks
Wrong section sizing or flush-base assumptions can cause subtle MM bugs, not just board-device failures. Because these values shape global memory representation, mistakes would be catastrophic and hard to localize.

## Test/Build Signals
Build signals are successful ARM memory subsystem compilation for SA1100. Runtime signals include correct recognition of discontiguous RAM banks and reliable cache/TLB maintenance under load and suspend/resume.
