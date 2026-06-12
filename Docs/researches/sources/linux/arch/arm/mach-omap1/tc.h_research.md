# Research: sources/linux/arch/arm/mach-omap1/tc.h

## Purpose
Defines OMAP1 traffic-controller and external memory-interface register addresses, chip-select memory windows, and a few EMIFS helper bit macros.

## Important APIs/data structures
- Register address macros such as `EMIFS_CONFIG`, `EMIFF_SDRAM_CONFIG`, `TC_TIMEOUT*`, and `OMAP_TC_OCPT*`.
- External chip-select physical base/size definitions `OMAP_CS0_PHYS` through `OMAP_CS3_SIZE`.
- EMIFS bit definitions `OMAP_EMIFS_CONFIG_FR`, `PDE`, `PWD_EN`, `BM`, `WP` and helper macros `EMIFS_CCS(n)` / `EMIFS_ACS(n)`.

## Control flow
None. This is a register-definition header.

## Dependencies
Requires general size macros like `SZ_64M` from surrounding kernel headers via includers. Used from both C and assembly contexts, with some definitions hidden from assembler.

## Integration points
Consumed by PM, sleep, and memory/board code that needs raw traffic-controller register addresses. The assembly suspend code specifically uses offsets derived from equivalent PM constants.

## Risks
The file is entirely hardware constants, so the main risk is stale or incorrect register definitions propagating into low-level MMIO code. Since many users perform direct writes, mistakes are severe.

## Test/build signals
Compilation of consumers is the main build signal. Runtime confidence comes from correct SDRAM/EMIFS behavior during suspend, boot, and external bus access.
