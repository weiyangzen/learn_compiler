# Research: sources/linux/drivers/w1/masters/amd_axi_w1.c

## Purpose
This file implements a W1 bus master driver for the AMD AXI 1-Wire programmable logic IP core. It uses memory-mapped registers and interrupts to perform timed 1-Wire reset, bit, and byte transactions.

## Important APIs/data structures
`struct amd_axi_w1_local` stores the device pointer, MMIO base, IRQ, atomic interrupt flag, wait queue, and `struct w1_bus_master`. Register and bit macros define the IP id/version registers, instruction register commands, status bits, control bits, and interrupt enables. W1 callbacks are `amd_axi_w1_touch_bit()`, `amd_axi_w1_read_byte()`, `amd_axi_w1_write_byte()`, and `amd_axi_w1_reset_bus()`.

## Control flow
Probe maps the platform resource, obtains the IRQ, requests it, enables the clock, validates the hardware IP id and major version, fills the W1 bus master callbacks, resets the IP, stores driver data, and registers the master with `w1_add_master_device()`. Transactions wait for `READY`, write an instruction, assert `GO`, wait for `DONE`, read data or presence bits as needed, and clear `GO`. The IRQ handler disables further IP interrupts, sets an atomic flag, and wakes waiters.

## Dependencies
The driver depends on platform device probing, device tree compatible `"amd,axi-1wire-host"`, MMIO helpers, clock management, IRQ handling, wait queues, bitfield helpers, and the W1 core API.

## Integration points
The W1 core calls the registered bus master operations to scan and communicate with 1-Wire slaves. Kconfig symbol `W1_MASTER_AMD_AXI` and the masters Makefile select this object.

## Risks
The W1 callback interface has limited error reporting, so timeout/interruption paths return inactive bus values such as `1` or `0xFF`. Poll loops rely on interrupt wakeups and `AXIW1_TIMEOUT`; hardware or IRQ failures can stall transactions until timeout. The driver rejects major versions other than 1, so newer incompatible or compatible hardware needs explicit update.

## Test/build signals
Build with `CONFIG_W1_MASTER_AMD_AXI`. Runtime signals include successful IP id/version validation, IRQ delivery, master registration, W1 bus reset detecting presence through `AXIW1_PRESENCE`, and byte/bit transactions completing without wait timeout logs.
