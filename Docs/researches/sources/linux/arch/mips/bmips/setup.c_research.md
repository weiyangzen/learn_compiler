# Research: sources/linux/arch/mips/bmips/setup.c

## Purpose
Main BMIPS platform setup file covering CFE init, DT-based bring-up, BMIPS-specific quirks, timer frequency setup, and late device population.

## Important APIs/Data Structures
- Key functions: `kbase_setup()`, `bcm3384_viper_quirks()`, `bcm63xx_fixup_cpu1()`, `bcm6328_quirks()`, `bcm6358_quirks()`, `bcm6368_quirks()`, `bmips_init_cfe()`, `prom_init()`, `plat_time_init()`, `plat_mem_setup()`
- Data structures/types: `struct bmips_quirk`, `struct device_node`
- Notable macros/constants: `RELO_NORMAL_VEC`, `REG_BCM6328_OTP`, `BCM6328_TP1_DISABLED`

## Control Flow
`prom_init()` caches the BMIPS CBR address, initializes CFE when present, and sets up BMIPS CPU/SMP support. `plat_mem_setup()` finds the DTB and applies compatibility-based quirk handlers from `bmips_quirk_list`. `device_tree_init()` unflattens the tree and finalizes SMP/CBR decisions. `plat_dev_init()` runs as an `arch_initcall()` for late DT-driven device population.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/bitops.h>`, `<linux/memblock.h>`, `<linux/ioport.h>`, `<linux/kernel.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/of_clk.h>`, `<linux/of_fdt.h>`, `<linux/libfdt.h>`, `<linux/smp.h>`, `<asm/addrspace.h>`
- Representative call dependencies: `kbase_setup()` -> `__raw_writel()`, `BMIPS_GET_CBR()`; `bcm3384_viper_quirks()` -> `region()`, `c()`; `bcm63xx_fixup_cpu1()` -> `vector()`, `memcpy()`, `__sync()`, `set_c0_cause()`, `cpumask_set_cpu()`; `bcm6328_quirks()` -> `OTP()`, `__raw_readl()`, `bcm63xx_fixup_cpu1()`

## Integration Points
Coordinates BMIPS IRQ, DMA, DT, CFE, and SMP support and installs platform-wide state used by the rest of the BMIPS subtree.

## Risks
- Unsupported hardware IDs or malformed boot state can hard-stop boot because this file uses `panic()` in some failure paths.
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(plat_dev_init)`.
- Runtime signal: timekeeping depends on the frequency or clocksource setup done here completing successfully.
