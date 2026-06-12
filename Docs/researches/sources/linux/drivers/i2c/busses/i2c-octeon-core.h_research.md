# Research: sources/linux/drivers/i2c/busses/i2c-octeon-core.h

## Purpose
`i2c-octeon-core.h` defines the shared register encodings, status constants, private controller state, MMIO helpers, and exported prototypes used by OCTEON/ThunderX I2C frontend drivers and `i2c-octeon-core.c`.

## Important APIs/Data Structures
The header defines SW_TWSI command bits, HLC opcode fields, low-level TWSI control bits, I2C status values, interrupt-register bits, TWSX mode/block register bits, and the low-speed frequency test macro. `struct octeon_i2c_reg_offset` describes per-frontend register offsets. `struct octeon_i2c` is the shared private object: wait queue, adapter, offsets, clock, IRQs, frequency data, MMIO base, mode flags, broken IRQ flags, interrupt callback pointers, atomic IRQ enable counters, and optional SMBus alert client state.

Inline helpers include `octeon_i2c_writeq_flush()`, indirect register read/write through SW_TWSI, control/data/status access macros, interrupt register accessors, and `octeon_i2c_is_otx2()` for PCI subsystem-derived chip detection.

## Control Flow
The header does not implement the transfer state machine, but it defines how the core accesses hardware. Register read/write helpers issue SW_TWSI commands, poll the valid bit until hardware completes, and optionally report invalid read data through an error pointer. Interrupt accessors write directly to the configured TWSI interrupt register offset. Frontend code fills `struct octeon_i2c` fields before adapter registration, and the shared core consumes those fields during waits, clocking, transfers, and recovery.

## Dependencies
The header depends on Linux atomic, bitfield, clock, device, I2C, SMBus, MMIO, kernel, and PCI headers. It assumes raw 64-bit MMIO access to controller CSRs and imports `struct pci_dev` for OcteonTX2 detection.

## Integration Points
Frontend drivers include this header to call `octeon_i2c_isr()`, `octeon_i2c_xfer()`, `octeon_i2c_init_lowlevel()`, `octeon_i2c_set_clock()`, and use `octeon_i2c_recovery_info`. Register offset macros allow platform and PCI register layouts to share the same core logic.

## Risks
The indirect register helpers silently return after 1000 tries on write timeout and return zero data on read timeout, with read error reporting only when the caller supplies an error pointer. Raw 64-bit access and flush-by-read semantics are hardware-specific. `octeon_i2c_is_otx2()` assumes a PCI device and should only be used when `i2c->dev` is backed by PCI. Adding fields to `struct octeon_i2c` affects all frontends.

## Test/Build Signals
Build signals are compile coverage of all frontends including this header, especially with PCI enabled. Runtime signals come indirectly from the core: valid-bit polling completing, correct CSR offsets, interrupt read/write behavior, low-level reset success, clock setup, transfers, and recovery callbacks using the shared structure fields.
