# Research: sources/linux/drivers/soc/fsl/qe/qe_io.c

## Purpose
This file provides low-level QE parallel I/O port configuration helpers. It maps the PIO register block, configures per-pin direction/open-drain/assignment bits, sets output data bits, and applies device-tree `pio-map` entries.

## Important APIs/Data Structures
Static state includes `par_io`, a pointer to mapped `struct qe_pio_regs` banks, and `num_par_io_ports`. Exported APIs are `par_io_init()`, `__par_io_config_pin()`, `par_io_config_pin()`, `par_io_data_set()`, and `par_io_of_config()`.

## Control Flow
`par_io_init()` maps the PIO register resource and reads `num-ports`. `par_io_config_pin()` validates initialization and port bounds, then delegates to `__par_io_config_pin()`. The low-level helper updates open-drain, direction, and assignment registers using one-bit and two-bit masks depending on whether the pin is in the first or second half of the bank. `par_io_of_config()` resolves a `pio-handle`, reads six-cell `pio-map` tuples, and configures each pin.

## Dependencies
The file depends on device-tree resource APIs, MMIO mapping, big-endian register accessors, and QE PIO definitions from `<soc/fsl/qe/qe.h>`. `gpio.c` calls `__par_io_config_pin()` directly for GPIO direction and pin mode changes.

## Integration Points
This is a shared helper for legacy QE drivers and the QE GPIO driver. Device-tree bindings using `pio-handle` and `pio-map` integrate board-level pin setup with this low-level register programming.

## Risks
There is little validation of pin number or two-bit field values in `__par_io_config_pin()`, so callers must pass sane arguments. `par_io_of_config()` returns `-1` instead of conventional errno values and leaks the parsed `pio` node on some error paths after successful `of_parse_phandle()`. The `has_irq` argument is accepted but not used.

## Test/Build Signals
Successful `par_io_init()` requires a valid resource and optional `num-ports`. Functional tests should verify register fields for direction, open-drain, assignment, and data writes. Build requires QE PIO register definitions and is included with core QUICC Engine support.
