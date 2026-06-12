# Research: sources/linux/arch/mips/bcm47xx/time.c

## Purpose
Initializes the BCM47xx high-precision timer frequency from SoC bus clocks, NVRAM, and board-specific overrides.

## Important APIs/Data Structures
- Key functions: `plat_time_init()`
- Data structures/types: `enum bcm47xx_board`

## Control Flow
`plat_time_init()` clears CP0 count/compare state, derives the clock from SSB or BCMA CPU clock helpers or from `clkfreq` NVRAM, applies hardcoded board exceptions, and stores the result in `mips_hpt_frequency`.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/ssb/ssb.h>`, `<asm/time.h>`, `<bcm47xx.h>`, `<bcm47xx_board.h>`
- Representative call dependencies: `plat_time_init()` -> `bcm47xx_board_get()`, `write_c0_count()`, `write_c0_compare()`, `ssb_cpu_clock()`, `bcma_cpu_clock()`, `bcm47xx_nvram_getenv()`

## Integration Points
Implements the standard MIPS `plat_time_init()` hook and depends on earlier bus and board detection.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Runtime signal: timekeeping depends on the frequency or clocksource setup done here completing successfully.
