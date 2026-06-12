# Research: sources/linux/arch/arm/mm/init.c

## Purpose
- Owns ARM memory subsystem initialization around memblock reservation, DMA-zone sizing, early PFN validity, strict kernel permission hardening, and freeing/poisoning of init and initrd memory.

## Important APIs/Data Structures
- Boot helpers `setup_dma_zone`, `arch_zone_limits_init`, `arm_memblock_init`, `bootmem_init`, and `arch_mm_preinit`.
- Memory validity/allocation helpers `pfn_valid` and `arm_memblock_steal`.
- Strict-RWX machinery `section_perm`, `section_update`, `set_section_perms`, `fix_kernmem_perms`, and `mark_rodata_ro`.
- Cleanup helpers `free_initmem`, `free_initrd_mem`, plus optional `execmem_arch_setup`.

## Control Flow
- Early boot parses deprecated ATAG initrd fields if present, computes PFN limits, sizes the DMA zone from the machine descriptor, reserves kernel/initrd/platform memory with memblock, and triggers contiguous DMA reservation.
- `arch_mm_preinit` performs architecture sanity checks and optional SWIOTLB bring-up before the full VM starts.
- When strict kernel permissions are enabled, stop-machine callbacks walk every user mm plus `init_mm` and retag section mappings so non-text becomes NX and text/rodata becomes read-only.
- Later cleanup poisons freed init/initrd memory with an undefined instruction pattern before releasing it so stray execution faults loudly.

## Dependencies
- Depends on memblock, DMA API, SWIOTLB, stop_machine, execmem, ptdump/debug support, and many ARM memory layout headers (`asm/page.h`, `asm/sections.h`, `asm/set_memory.h`, etc.).
- Interacts with machine descriptors and platform reservation hooks from `asm/mach/arch.h` and `asm/mach/map.h`.

## Integration Points
- Forms the bridge between architecture boot code and the generic Linux memory-management core.
- Feeds `dma-mapping.c` via DMA limits/reservations and uses `dump.c`/`arm_debug_checkwx()` style tooling to validate strict-RWX state.
- Execmem setup influences module/JIT text allocation policy on ARM.

## Risks
- Memory reservation and permission retagging bugs can break boot very early or silently leave the kernel writable/executable where it should not be.
- The stop-machine permission update spans all mm contexts and is sensitive to section alignment assumptions and CPU feature detection.

## Test/Build Signals
- Build behavior varies with `CONFIG_ZONE_DMA`, `CONFIG_HAVE_ARCH_PFN_VALID`, `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_EXECMEM`, and `CONFIG_ARM_LPAE`.
- Boot logs reveal memblock reservations, deprecated initrd tags, icache mismatch notices, and strict-permission errors/warnings.
