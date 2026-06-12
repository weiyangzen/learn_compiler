# Research: sources/linux/arch/arm/mach-omap1/sram-init.c

## Purpose
Detects and maps OMAP1 internal SRAM, manages a simple top-down SRAM allocator for executable code, and installs SRAM-resident clock-reprogramming code.

## Important APIs/data structures
- `omap_sram_push_address()` and `omap_sram_push()`: allocate/copy functions into SRAM while preserving executable permissions.
- `omap_detect_and_map_sram()`: chooses SRAM size by CPU type, maps it executable, clears most of it, and sets page protections.
- `_omap_sram_reprogram_clock` and `omap_sram_reprogram_clock()`: wrapper around the copied SRAM routine.
- Globals tracking SRAM base, start, skip area, size, and current ceiling.

## Control flow
`omap1_sram_init()` detects/maps SRAM, then copies `omap1_sram_reprogram_clock` from `sram.S` into SRAM using `omap_sram_push()` and stores the callable function pointer. Allocation is top-down from `omap_sram_ceil`, rounded to `FNCPY_ALIGN`. Each pushed function temporarily flips page permissions RW, uses `fncpy()`, then restores ROX.

## Dependencies
Depends on CPU detection from `soc.h`, ARM executable ioremap helpers, cache/TLB related headers, `fncpy`, and the assembly function/size symbols declared in `sram.h`.

## Integration points
Provides the SRAM service layer used by clock and PM code needing routines safe to run while external memory/clock configuration changes. It reserves the initial SRAM bytes for bootloader compatibility.

## Risks
The SRAM sizing logic is heuristic and intentionally avoids probing secure SRAM because writes could hang the system. Space accounting is manual and bounded only by runtime checks. Incorrect permissions or copied sizes would break low-level clock/PM code in hard-to-debug ways.

## Test/build signals
Build/link requires the SRAM assembly symbols. Runtime logs include failures to detect size, map SRAM, or allocate space. Successful low-level clock reprogramming through the wrapper is the main operational signal.
