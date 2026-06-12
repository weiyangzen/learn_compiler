# Research: sources/linux/arch/arm/mach-s3c/cpu.h

## Purpose
Defines Samsung CPU identification helpers and the per-CPU initialization table used by legacy S3C platform boot code.

## Important APIs/Data Structures
- Declares `samsung_cpu_id` and CPU ID/mask constants for S3C6400, S3C6410, and S5PV210.
- `IS_SAMSUNG_CPU()` generates the inline `is_samsung_*()` predicates; `soc_is_s3c6400()`, `soc_is_s3c6410()`, and `soc_is_s3c64xx()` are derived from them.
- `struct cpu_table` holds `idcode`, `idmask`, `map_io`, `init_uarts`, `init`, and `name` callbacks/metadata.
- Declares `s3c_init_cpu()`, `s3c64xx_init_cpu()`, `s3c24xx_init_uarts()`, and `s3c24xx_init_uartdevs()`.

## Control Flow
Most logic is inline predicate evaluation. The actual table-driven flow occurs in `init.c`, which uses the declarations here to pick the right CPU entry and initialization callbacks.

## Dependencies
Depends on configuration symbols for whether the `soc_is_*` helpers are active and on several forward declarations for UART and mapping types.

## Integration Points
Used across `cpu.c`, `cpuidle-s3c64xx.c`, `gpio-samsung.c`, and `init.c` as the shared CPU-identification contract.

## Risks
Wrong ID masks or table definitions would misroute platform init and GPIO/cpuidle feature selection.

## Test/Build Signals
Compilation of users plus correct runtime CPU detection are the main signals.
