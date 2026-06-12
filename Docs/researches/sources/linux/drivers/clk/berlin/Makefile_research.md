# Research: sources/linux/drivers/clk/berlin/Makefile

## Purpose
Declares how the Berlin clock drivers are built and which SoC-specific objects are enabled for each machine configuration.

## Important APIs/Data Structures
- `obj-y += berlin2-avpll.o berlin2-pll.o berlin2-div.o`
- `obj-$(CONFIG_MACH_BERLIN_BG2) += bg2.o`
- `obj-$(CONFIG_MACH_BERLIN_BG2CD) += bg2.o`
- `obj-$(CONFIG_MACH_BERLIN_BG2Q) += bg2q.o`

## Control Flow
There is no runtime logic. Build-time selection always includes the common Berlin helpers and conditionally adds the BG2/BG2CD or BG2Q top-level clock-registration units based on Kconfig machine targets.

## Dependencies
- Depends on machine-specific Kconfig symbols.
- The helper objects are shared prerequisites for both BG2 and BG2Q registration files.

## Integration Points
- Encodes the split between reusable helper layers (`berlin2-avpll`, `berlin2-pll`, `berlin2-div`) and SoC integration layers (`bg2`, `bg2q`).

## Risks
- If a future Berlin machine needs only part of the helper stack, `obj-y` forces those helpers in unconditionally for the directory.
- Missing Kconfig coverage would prevent the corresponding SoC registration unit from being linked even though helpers build.

## Test/Build Signals
- This file is itself a build signal: it determines which objects enter the kernel image.
- No runtime or test logic.
