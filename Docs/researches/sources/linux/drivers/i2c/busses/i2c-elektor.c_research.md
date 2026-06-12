# Research: sources/linux/drivers/i2c/busses/i2c-elektor.c

## Purpose
This legacy ISA driver adapts PCF8584-style Elektor I2C hardware to the Linux I2C core using the generic `i2c-algo-pcf` algorithm. It supports either I/O port or memory-mapped access and optional IRQ-driven waiting.

## Important APIs/Data Structures
The driver uses module parameters `base`, `irq`, `clock`, `own`, and `mmapped`. Global `base_iomem`, wait queue `pcf_wait`, `pcf_pending`, and spinlock implement the single supported device instance. `struct i2c_algo_pcf_data pcf_isa_data` provides low-level `setpcf`, `getpcf`, `getown`, `getclock`, and `waitforpin` callbacks. `pcf_isa_ops` is the single adapter.

## Control Flow
The ISA driver's `elektor_match()` sets defaults and, on Alpha, can auto-detect an API UP2000-style memory-mapped PCF8584 behind a Cypress bridge. `elektor_probe()` initializes the wait queue, maps I/O or memory resources through `pcf_isa_init()`, attaches the parent device, and registers the PCF bus through `i2c_pcf_add_bus()`. Low-level reads/writes access two PCF registers; control writes enable PCF interrupts when an IRQ is configured. `pcf_isa_waitforpin()` either waits for IRQ notification or delays briefly in polling mode. Removal unregisters the adapter and releases IRQ/resources.

## Dependencies
It depends on ISA driver support, `i2c-algo-pcf`, IO port or MMIO mapping APIs, optional PCI probing for Alpha-specific detection, IRQs, and wait queues.

## Integration Points
It registers through `module_isa_driver()`. The real I2C protocol implementation lives in `i2c-algo-pcf`; this file supplies board-specific PCF8584 byte access and timing/address parameters.

## Risks
The design is intentionally single-instance because callback signatures lack per-device arguments. Module parameters are hardware-critical and unsafe if wrong. IRQ wait uses a short two-second timeout and falls back to polling if IRQ request fails. Legacy Alpha-specific double writes and board detection are fragile.

## Test/Build Signals
Build requires ISA and PCF algorithm support. Runtime signals include successful resource request/map, optional IRQ request, `i2c_pcf_add_bus()` success, register read/write debug traces, and clean release of I/O or memory regions on failure/remove.
