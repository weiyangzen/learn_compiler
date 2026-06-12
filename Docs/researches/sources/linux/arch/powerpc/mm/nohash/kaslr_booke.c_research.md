# Research: sources/linux/arch/powerpc/mm/nohash/kaslr_booke.c

## Purpose
Implements early and late kernel address-space layout randomization for relocatable nohash BookE kernels. It chooses a legal relocation target within the initial linear mapping while avoiding reserved firmware and boot artifacts.

## Important APIs and Data Structures
- Public entry points are `kaslr_early_init()` and `kaslr_late_init()`.
- The main state container is `struct regions`, which records physical range limits plus DTB, initrd, crashkernel, and reserved-memory exclusions.
- Helper functions include `get_boot_seed()`, `get_kaslr_seed()`, `overlaps_reserved_region()`, `kaslr_choose_location()`, and `kaslr_legal_offset()`.

## Control Flow
The code first captures the boot command line and respects `nokaslr`. It builds a weak entropy seed from the banner, FDT, timebase, and optional `kaslr-seed`, computes the RAM window that can actually be represented by TLBCAMs, gathers DT/initrd/crashkernel/reserved-memory exclusions, and then searches backward through 64MB-aligned windows for a legal kernel placement.

If a non-zero offset is chosen, `kaslr_early_init()` updates kernel base globals, may install an extra TLB entry for relocation, copies the kernel image to the new location, flushes icache, and jumps into relocated execution. `kaslr_late_init()` later wipes the original kernel image if relocation occurred.

## Dependencies
Depends on BookE CAM-mapping helpers, memblock limits, FDT/libfdt parsing, crashkernel parsing, cache flush helpers, and relocatable-kernel support from `mmu_decl.h`.

## Integration Points
This file is built only with `CONFIG_RANDOMIZE_BASE` and is called from the e500 relocation path. It bridges firmware memory reservation data with low-level relocation machinery.

## Risks
Entropy quality is intentionally limited if firmware does not provide `kaslr-seed`, and the code logs that case. More importantly, the legality checks must match all boot-time reservations; missing one can relocate the kernel over the DTB, initrd, crashkernel reservation, or other firmware-owned memory.

## Test and Build Signals
Compiled only under `CONFIG_RANDOMIZE_BASE`. Runtime behavior depends on `nokaslr`, presence of `kaslr-seed`, and whether enough CAM-addressable low memory exists to make relocation meaningful.
