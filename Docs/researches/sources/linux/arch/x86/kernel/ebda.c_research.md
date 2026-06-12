# Research: sources/linux/arch/x86/kernel/ebda.c

## Purpose
This file conservatively reserves the legacy BIOS/EBDA area below 1 MiB so the kernel does not treat firmware-owned conventional-memory regions as free RAM.

## Important APIs/data structures
- `reserve_bios_regions()`: single exported init routine.
- Legacy constants for the BIOS RAM-size pointer at `0x413` and sanity bounds for the inferred BIOS start address.

## Control flow
- The routine first honors `x86_platform.legacy.reserve_bios_regions`; paravirtual platforms can disable the entire policy.
- It reads the conventional-memory size from BIOS data area offset `0x413`, converts it from KiB to bytes, and clamps clearly bogus values.
- It then queries the EBDA start address and, if it lies below the inferred BIOS region, uses the EBDA start as the reservation boundary.
- Finally it reserves the entire range from that boundary to 1 MiB with `memblock_reserve()`.

## Dependencies
- Early memblock allocator, x86 setup/platform hooks, and BIOS EBDA helpers.

## Integration points
- Feeds directly into early low-memory reservation before general page allocation is established.
- Helps preserve firmware data areas and the low-memory SMP trampoline region.

## Risks
- The policy is intentionally over-conservative; it may hide a small amount of usable RAM to avoid catastrophic firmware-memory corruption.
- Bad platform hooks or incorrect EBDA reporting can still leave holes if firmware is especially broken.

## Test/build signals
- Runtime effects are visible indirectly in low-memory memblock reservations and stability on firmware-heavy systems.
- Particularly relevant on bare metal and less so on paravirtual guests that disable the hook.
