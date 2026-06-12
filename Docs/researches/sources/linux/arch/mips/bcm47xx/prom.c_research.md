# Research: sources/linux/arch/mips/bcm47xx/prom.c

## Purpose
Handles early BCM47xx firmware handoff by enumerating memory, setting the system type, enabling early serial output, and probing unsupported extra RAM ranges.

## Important APIs/Data Structures
- Key functions: `bcm47xx_set_system_type()`, `prom_init_mem()`, `prom_init()`, `early_tlb_init()`, `bcm47xx_prom_highmem_init()`
- Data structures/types: `struct cpuinfo_mips`
- Notable macros/constants: `BCM47XX_SERIAL_ADDR`, `EXTVBASE`, `ENTRYLO`

## Control Flow
`prom_init()` is the entry path: it caches BMIPS CBR state when available, sets the machine string, calls `prom_init_mem()` to import CFE memory ranges into `memblock`, and wires up early 8250 output. The optional highmem path uses `early_tlb_init()` plus temporary mappings to detect mirrored memory above lowmem.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/types.h>`, `<linux/kernel.h>`, `<linux/memblock.h>`, `<linux/spinlock.h>`, `<linux/ssb/ssb_driver_chipcommon.h>`, `<linux/ssb/ssb_regs.h>`, `<linux/smp.h>`, `<asm/bmips.h>`, `<asm/bootinfo.h>`, `<bcm47xx.h>`, `<bcm47xx_board.h>`
- Representative call dependencies: `bcm47xx_set_system_type()` -> `snprintf()`; `prom_init_mem()` -> `cfe_enummem()`, `CFE()`, `CPHYSADDR()`, `pr_debug()`, `memcmp()`, `memblock_add()`; `prom_init()` -> `BMIPS_GET_CBR()`, `prom_init_mem()`, `setup_8250_early_printk_port()`, `CKSEG1ADDR()`; `early_tlb_init()` -> `write_c0_pagemask()`, `write_c0_wired()`, `local_flush_tlb_all()`

## Integration Points
Runs in the earliest boot phase before normal drivers exist and feeds later setup, memory management, and early printk code.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
