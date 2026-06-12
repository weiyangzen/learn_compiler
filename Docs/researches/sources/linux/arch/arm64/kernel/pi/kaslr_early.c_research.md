# Research: sources/linux/arch/arm64/kernel/pi/kaslr_early.c

## Purpose
Computes the very-early KASLR virtual offset for relocatable arm64 boot before ordinary global state is usable.

## Important APIs/Data Structures
Exports `kaslr_early_init()` and uses the helper `get_kaslr_seed()` to pull and scrub `kaslr-seed` from `/chosen` in the FDT.

## Control Flow
`kaslr_early_init()` first honors `nokaslr`/feature override disablement, then tries to read and zero the FDT seed. If none exists, it falls back to RNDR-based architectural randomness when available. The resulting 64-bit seed is scaled into the middle half of the vmalloc area so the kernel avoids the outer quarters of the virtual range.

## Dependencies
Depends on libfdt, arm64 random-number instructions, memory layout constants like `VMALLOC_END` and `KIMAGE_VADDR`, and the PI helper declarations in `pi.h`.

## Integration Points
Used from the PI early mapper before final kernel virtual placement is chosen. Its return value feeds relocation and mapping decisions in `map_kernel.c`.

## Risks
This code runs under strict PI constraints and cannot depend on normal globals or absolute addressing. It also deliberately mutates the FDT property in place to consume the seed, so callers must pass a writable mapped FDT.

## Test/Build Signals
No runtime logging here; the observable policy is in the seed-scrubbing behavior and the vmalloc-middle-half placement formula.
