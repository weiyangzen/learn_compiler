# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_mmu_defs.h

## Purpose
This header defines Rogue MMU hardware encodings for BIF data masters, virtual-address indices, page-table entry sizes, page sizes, and PC/PD/PT entry bitfields.

## Important APIs/Data Structures
- BIF DM encodings for vertex, pixel, compute, transfer, firmware/meta, host, and parameter-management traffic.
- Virtual address index shifts and masks for page catalog, page directory, and page table levels.
- Entry counts and entry sizes for PC, PD, and PT levels.
- Page-size encodings from 4 KiB through 2 MiB.
- PT, PD, and PC data bitfields for base addresses, valid bits, pending bits, cache behavior, read-only, and SLC bypass.

## Control Flow
There is no executable flow. MMU code uses these definitions to compose and interpret page-table entries and validate address layout.

## Dependencies
- No external includes; the header is pure macro definitions.
- Included by `pvr_vm.h`, which exposes VM APIs relying on Rogue page-table constants.

## Integration Points
- PowerVR MMU implementation uses these bit definitions when creating page tables and mapping GEM objects.
- `pvr_vm.c` depends on page-table address limits through `pvr_vm.h` and related MMU headers.
- UAPI heap and mapping rules must stay compatible with the MMU address space described here.

## Risks
- Bitfield constants are hardware ABI. Incorrect masks or shifts can corrupt page tables and cause GPU faults.
- Multiple page sizes are defined, while current VM code notes fixed-depth 4 KiB PTE operation; enabling other sizes requires careful cross-checking.
- No compile-time layout assertions exist because the file is macro-only.

## Test/Build Signals
- Build coverage comes from compiling PowerVR VM/MMU code.
- Runtime signals are MMU map/unmap success, GPU page faults, and firmware/device access behavior.
