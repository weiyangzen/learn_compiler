# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_heap_config.h

## Purpose
This header defines the Rogue device virtual address heap layout for application memory contexts and the kernel-only firmware heap position. It documents reserved, free, and named ranges across a 1 TiB virtual address space.

## Important APIs/Data Structures
- General application heap: `ROGUE_GENERAL_HEAP_BASE` at `0x8000000000` and `ROGUE_GENERAL_HEAP_SIZE` of `SZ_128G`.
- PDS code/data heap: `ROGUE_PDSCODEDATA_HEAP_BASE` and `ROGUE_PDSCODEDATA_HEAP_SIZE`.
- Region-header quirk heap: `ROGUE_RGNHDR_HEAP_BASE` and `ROGUE_RGNHDR_HEAP_SIZE`, positioned for BRN63142 aliasing constraints.
- USC code heap: `ROGUE_USCCODE_HEAP_BASE` and `ROGUE_USCCODE_HEAP_SIZE`.
- Firmware heap base: `ROGUE_FW_HEAP_BASE`, documented as kernel-only and not exposed to userspace.
- Transfer/fragment and visibility-test heaps: `ROGUE_TRANSFER_FRAG_HEAP_*` and `ROGUE_VISTEST_HEAP_*`.

## Control Flow
There is no runtime flow. Memory-context creation code uses these base/size constants to reserve and expose GPU virtual heaps. Hardware setup uses the PDS and USC base definitions for global register programming.

## Dependencies
The file includes `<linux/sizes.h>` for `SZ_*` constants. It otherwise contains fixed address constants and layout comments.

## Integration Points
The heap layout feeds GPU VM setup, userspace allocation policy, firmware heap allocation, and register programming for PDS/USC execution bases. It also integrates with BRN-specific render target behavior through the region-header heap placement.

## Risks
- Base addresses must be multiples of 4 MiB and must not overlap reserved ranges; changing one heap requires rechecking the full virtual map.
- PDS and USC heap bases are programmed globally, so all client configurations must agree on them.
- The firmware heap is documented as kernel-only; exposing it to userspace would be a security and correctness problem.
- The BRN63142 region-header placement is constraint-driven. Moving it can reintroduce PB address aliasing.

## Test/Build Signals
- Build coverage validates constants from `<linux/sizes.h>`.
- VM initialization tests should check heap ranges for overlap, alignment, and expected user/kernel visibility.
- Hardware workload tests using PDS, USC, transfer, visibility, and BRN63142 region headers validate that the address map works in practice.
