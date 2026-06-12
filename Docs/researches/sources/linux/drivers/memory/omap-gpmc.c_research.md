# Research: sources/linux/drivers/memory/omap-gpmc.c

## Purpose
This driver manages the TI OMAP General-Purpose Memory Controller. It programs chip-select timing/configuration, allocates GPMC address windows, exposes helper APIs for NAND and OneNAND children, provides an IRQ domain for NAND and wait-pin interrupts, exposes wait pins as GPIO inputs, and saves/restores context for PM.

## Important APIs/Data Structures
Important state includes `struct gpmc_device`, `struct gpmc_cs_data`, `struct gpmc_cs_config`, `struct omap3_gpmc_regs`, and `struct gpmc_waitpin`. Exported APIs include `gpmc_cs_write_reg()`, `gpmc_calc_divider()`, `gpmc_cs_set_timings()`, `gpmc_cs_request()`, `gpmc_cs_free()`, `gpmc_configure()`, `gpmc_omap_get_nand_ops()`, `gpmc_omap_onenand_set_timings()`, `gpmc_calc_timings()`, `gpmc_cs_program_settings()`, and `gpmc_read_settings_dt()`.

## Control Flow
Probe maps config/data resources, gets IRQ and functional clock, parses DT chip-select/wait-pin counts, allocates wait-pin state, enables runtime PM, detects revision-derived capabilities, initializes existing memory windows, registers GPIOs and IRQ domain, probes child nodes, and registers a CPU PM notifier. Child probing allocates a CS, parses settings/timings, remaps the CS to the DT address, handles NAND-specific width/write-protect setup, reserves wait pins, writes CONFIG1 and timing registers, enables the CS, and creates child devices.

## Dependencies
The driver depends on platform resources, OF parsing, irqdomain, GPIO chip APIs, PM runtime, CPU PM notifiers, clock APIs, NAND platform data headers, and `linux/omap-gpmc.h` structures.

## Integration Points
It matches OMAP2/3/4/5, AM335x, and AM64 compatibles. NAND and OneNAND drivers consume exported helpers and register maps. DT child nodes provide `reg`, `gpmc,*` timing/settings, NAND bus width, and wait-pin properties.

## Risks
The file has many global controller variables, so multi-instance support is not apparent. Timing conversion mixes ps and ns, with a TODO noting legacy conversion. Bootloader timing fallback can instantiate children without full DT timings. Memory-window allocation/remap requires 16 MB granularity and careful resource locking.

## Test/Build Signals
Build should cover OF and non-OF stubs, exported symbols, GPIO/IRQ domain support, and PM sleep paths. Runtime signals include revision logs, successful child probing, valid NAND ops pointers, wait-pin IRQ/GPIO behavior, context restore after suspend or CPU cluster PM, and no resource leaks on remove.
