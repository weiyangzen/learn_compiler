# Research: sources/linux/arch/s390/boot/kaslr.c

## Purpose
This file implements the boot-time randomness and placement logic behind s390 KASLR. It chooses a hardware-backed random source, enumerates valid placement slots within usable physical memory while honoring reserved regions, and returns randomized physical positions for the kernel image and related sections.

## Important APIs/Data Structures
The public APIs are get_random and randomize_within_range. Important local data structures are prno_parm and prng_parm, which match CPACF PRNO and KMC PRNG parameter formats, plus the temporary reserved_range array used to sort and scan exclusions. Helper routines include check_prng, sort_reserved_ranges, and iterate_valid_positions.

## Control Flow
check_prng first determines whether any boot-time PRNG support exists and prefers TRNG over SHA-512 DRNG over the older TDES PRNG. get_random seeds the chosen mechanism from the TOD clock and returns a value modulo the caller limit. randomize_within_range snapshots the current reserved ranges, sorts them, counts valid aligned placements below the dynamic-allocation frontier, draws a random slot number, and then walks the same search space again to return the concrete address.

## Dependencies
It depends on CPACF queries and instructions, TOD clock access, physmem usable-range iteration, the reserved-range model from physmem_info, and the boot command-line decision on whether KASLR is enabled at all.

## Integration Points
startup.c uses get_random when choosing the virtual kernel layout and randomize_within_range when placing the decompressed image and .amode31 region physically. The file also intentionally coordinates with physmem_alloc_pos semantics from physmem_info so randomized placements do not collide with top-down dynamic allocations.

## Risks
The algorithm is only as good as the early hardware randomness and the correctness of the reserved-range snapshot. A stale or incomplete reservation model could produce overlapping placements, while any failure to discover PRNG support disables KASLR and changes memory layout predictably.

## Test/Build Signals
Build-time signals are successful CPACF-related compilation for s390. Runtime signals are the debug logs printed by startup.c that show randomized kernel ranges, plus stable non-overlapping placement under varied memory maps and command-line settings.
