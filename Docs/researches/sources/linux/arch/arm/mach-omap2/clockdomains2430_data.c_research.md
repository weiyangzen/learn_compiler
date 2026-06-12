# Research: sources/linux/arch/arm/mach-omap2/clockdomains2430_data.c

## Purpose
Defines OMAP2430-specific clockdomains and wakeup dependency data and registers them with the generic clockdomain framework.

## Important APIs/data structures
- Wakeup dependency arrays `core_2430_wkdeps[]`, `mpu_2430_wkdeps[]`, and `mdm_2430_wkdeps[]`.
- Static `struct clockdomain` objects for `mpu`, `mdm`, `dsp`, `gfx`, `core_l3`, `core_l4`, and `dss` domains.
- `clockdomains_omap243x[]` and `omap243x_clockdomains_init()`.

## Control flow
`omap243x_clockdomains_init()` exits unless `cpu_is_omap243x()`, then registers OMAP2 clockdomain ops, the local domain table, and completes framework initialization.

## Dependencies
Relies on the generic clockdomain framework, PRM/CM register-bit definitions, shared dependency tables from `clockdomains2xxx_3xxx_data.c`, and CPU detection.

## Integration points
Supplies the OMAP2430-specific variant of the static clockdomain topology consumed by `clockdomain.c`.

## Risks
Comments call out a potential issue: `core_l3` and `core_l4` share the same dependency bit without additional usecounting. Hardware dependencies not changeable in software are also not encoded.

## Test/build signals
CPU-gated init and successful framework registration are the main signals. Runtime correctness shows up as sane wake and idle transitions on OMAP2430 hardware.
