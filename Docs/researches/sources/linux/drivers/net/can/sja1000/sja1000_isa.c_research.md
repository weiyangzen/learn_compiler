# Research: sources/linux/drivers/net/can/sja1000/sja1000_isa.c

## Purpose
This file implements a legacy ISA-bus wrapper for SJA1000 controllers configured through module parameters. It creates platform devices for up to eight manually specified controllers and binds each to the shared SJA1000 core.

## Important APIs/data structures
Module parameter arrays `port`, `mem`, `irq`, `clk`, `cdr`, `ocr`, and `indirect` describe each possible device. Accessors cover memory-mapped I/O, direct port I/O, and indirect address/data port I/O. `sja1000_isa_devs[]` tracks generated platform devices, and `indirect_lock[]` serializes indirect register cycles.

## Control flow
Module init validates each parameter slot, creates platform devices for complete port/mem plus IRQ entries, and registers `sja1000_isa_driver`. Probe reserves I/O or memory regions, maps memory if needed, allocates an SJA1000 netdevice, assigns accessors and clock/OCR/CDR defaults, sets IRQ flags, and calls `register_sja1000dev()`. Remove unregisters the CAN device, releases regions or mappings, and frees the netdevice. Module exit unregisters driver and generated platform devices.

## Dependencies
It depends on platform device APIs, ISA-style port I/O, memory region reservation, `ioremap()`, IRQ constants, SocketCAN helpers, and `sja1000.h`.

## Integration points
The driver is a bridge between module-parameter hardware description and the SJA1000 core. It exposes devices named `sja1000_isa`, but actual CAN behavior comes from the core netdev operations after `register_sja1000dev()`.

## Risks
The driver trusts manually supplied resources; wrong port, memory, IRQ, or indirect settings can collide with other hardware or fail probing. The fallback behavior reuses slot 0 clock/OCR/CDR/indirect settings for later slots, which is convenient but can surprise mixed hardware setups. Indirect mode depends on `dev_id` indexing into `indirect_lock[]`.

## Test/build signals
Build requires the SJA1000 core and ISA/platform support. Runtime signals include creation messages for platform devices, successful region reservation, `register_sja1000dev()` success, and CAN traffic on each configured `dev_id`.
