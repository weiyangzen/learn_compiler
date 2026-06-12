# Research: sources/linux/drivers/mfd/stmpe.h

## Purpose

This local header defines the private STMPE core/transport interface, variant metadata structures, transport callback contract, register index constants, and variant-specific register/IRQ bit definitions used by the STMPE MFD implementation.

## Important APIs/Data Structures

- `extern const struct dev_pm_ops stmpe_dev_pm_ops` shares core PM callbacks with transports.
- `stmpe_dump_bytes()` is a debug-only byte dump helper.
- `struct stmpe_variant_block` connects an MFD cell, IRQ base, and STMPE block bit.
- `struct stmpe_variant_info` describes one chip variant's identity, GPIO count, alternate-function layout, register table, child blocks, IRQ count, and callbacks.
- `struct stmpe_client_info` is the bus transport callback table passed to `stmpe_probe()`.
- `stmpe_probe()` and `stmpe_remove()` are declared for transport drivers.
- Numerous `STMPE*` register and IRQ macros encode variant layouts.

## Control Flow

The header has no executable flow, but it shapes runtime flow in `stmpe.c`: transport drivers fill `struct stmpe_client_info`, core probe selects a `struct stmpe_variant_info`, and child setup uses each `struct stmpe_variant_block` to fill IRQ resources and create MFD cells.

## Dependencies

The header depends on Linux device, MFD core, printk, types, and public STMPE definitions from `<linux/mfd/stmpe.h>`.

## Integration Points

`stmpe-i2c.c` and `stmpe-spi.c` include this header to provide transport callbacks and call the common core. `stmpe.c` includes it for all private variant and register definitions. Child drivers indirectly depend on the exported core APIs declared here.

## Risks

The register-index model relies on every variant register table filling the indices its callbacks and child drivers use. Typos in macros, such as timeout or enable bit names, propagate into runtime register programming. The transport callback structure stores opaque `void *client`, so transports and core must agree on the concrete object type.

## Test/Build Signals

Build signals include all STMPE source files compiling against the same private contract. Review signals include complete register-index coverage per variant, correct IRQ numbering constants, and matching transport callback signatures for I2C and SPI implementations.
