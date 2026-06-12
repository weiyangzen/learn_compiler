# Research: sources/linux/arch/sparc/prom/init_64.c

## Purpose
Bootstraps the SPARC64 PROM interface by installing the CIF handler, locating `/chosen`, discovering stdout and firmware version strings, and reporting PROM identity.

## Important APIs/Data Structures
- Entry points: `prom_init()` and `prom_init_report()`.
- Important globals: `prom_version`, `prom_stdout`, and `prom_chosen_node`.

## Control Flow
- `prom_init()` installs the CIF handler with `prom_cif_init()`, resolves the chosen node, fetches the stdout handle, reads the `/openprom` version property, and emits an initial newline.
- `prom_init_report()` later prints the version string and root compatibility information through `printk()`.

## Dependencies
- Depends on `prom_finddevice()`, `prom_getint()`, `prom_getstring()`, and the p1275 command path.

## Integration Points
- Serves as the SPARC64 entry point for PROM library initialization before other PROM services are used.

## Risks
- Failure to locate `/chosen` or `/openprom` is fatal, so this code is sensitive to firmware tree shape and naming assumptions.

## Test/Build Signals
- Runtime signals are the PROM identity messages and a valid stdout handle for later console writes.
