# Research: sources/linux/drivers/i2c/busses/i2c-pca-isa.c

## Purpose

This file supports PCA9564/PCA9665 I2C controllers attached through legacy ISA I/O ports. It adapts raw `inb()`/`outb()` register access, an optional IRQ, and module parameters into the generic `i2c-algo-pca` algorithm.

## Important APIs and Data Structures

The module parameters `base`, `irq`, and `clock` define the I/O base address, optional interrupt line, and controller clock rate. `pca_isa_data` is a `struct i2c_algo_pca_data` containing callbacks for byte register access, completion waiting, and reset. `pca_isa_ops` is the single global `struct i2c_adapter` with `algo_data = &pca_isa_data` and a one-second timeout.

The callback API is narrow: `pca_isa_writebyte()` writes `base + reg`, `pca_isa_readbyte()` reads `base + reg`, `pca_isa_waitforcompletion()` waits for `I2C_PCA_CON_SI`, and `pca_isa_resetchip()` only warns because no software reset is known.

## Control Flow

`pca_isa_match()` only allows binding when `base` is non-zero; if `irq` is not set it warns that polling will be used. Probe initializes the wait queue, validates the legacy I/O port on PPC, requests the four-byte I/O region, optionally requests the IRQ, sets `pca_isa_data.i2c_clock`, and registers the bus with `i2c_pca_add_bus()`.

During transfers, the algorithm calls into the read/write callbacks and then waits either by sleeping on `pca_wait` until the status interrupt bit appears or by polling every 100 microseconds until `adapter.timeout`. The interrupt handler only wakes the wait queue.

Remove unregisters the adapter, disables and frees the IRQ if one was requested, and releases the I/O region.

## Dependencies

The file depends on ISA driver infrastructure, legacy I/O port helpers, optional PPC `check_legacy_ioport()`, Linux wait queues, IRQ APIs, and `linux/i2c-algo-pca.h`. It does not implement I2C transactions itself; that comes from the PCA algorithm layer.

## Integration Points

Users must provide module parameters because the driver cannot discover ISA resources automatically. The adapter name appears as `PCA9564/PCA9665 ISA Adapter`. `module_isa_driver(pca_isa_driver, 1)` registers one ISA instance.

## Risks

The global adapter/data design assumes only one controller instance. A missing `base` prevents matching, while an incorrect `base` or forced IRQ can touch unrelated legacy hardware. Reset is a warning-only stub, so a wedged controller may require external reset. Polling mode is functional but less responsive and can mask missing interrupt configuration.

## Test and Build Signals

Build signals include successful compilation with ISA and `i2c-algo-pca` support. Runtime validation requires loading with a valid `base` and optional `irq`, observing I/O region reservation, successful `i2c_pca_add_bus()`, and basic read/write transactions through the I2C adapter. Error-path tests should cover missing `base`, busy I/O region, failed IRQ request, and polling fallback.
