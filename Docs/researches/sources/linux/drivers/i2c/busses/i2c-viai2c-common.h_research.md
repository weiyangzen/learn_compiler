# Research: sources/linux/drivers/i2c/busses/i2c-viai2c-common.h

## Purpose
`i2c-viai2c-common.h` defines the shared register map, bit fields, state enums, core state structure, and exported function prototypes for VIA/Wondermedia/Zhaoxin I2C controller drivers.

## Important APIs/Data Structures
The main data structure is `struct viai2c`, embedding `i2c_adapter`, `completion`, device/MMIO/clock/IRQ references, transfer state, selected mode, platform ID, and optional platform-private data. Enums distinguish `VIAI2C_PLAT_WMT` vs `VIAI2C_PLAT_ZHAOXIN`, and byte vs FIFO modes.

## Control Flow
The header does not implement control flow, but it defines the contract used by common and platform-specific code: platform probes call `viai2c_init()`, adapter algorithms call `viai2c_xfer()` or variants, and ISRs call `viai2c_irq_xfer()` to advance active transfers.

## Dependencies
It includes I2C, interrupt, IO, module, delay, OF IRQ, and platform-device headers. Register macros cover CR, TCR, CSR, ISR, IMR, CDR, TR, and MCR offsets and bit masks.

## Integration Points
Both `i2c-viai2c-wmt.c` and `i2c-viai2c-zhaoxin.c` include this header. The shared structure is the ABI between platform wrappers and `i2c-viai2c-common.c`.

## Risks
Because platform-specific code shares one mutable state layout, changes to transfer fields or register semantics can affect multiple controllers. The common timeout value is fixed at 1000 ms for all users.

## Test/Build Signals
Compilation validates macro/prototype consistency across common, WMT, and Zhaoxin sources. Runtime validation comes indirectly through the platform drivers' IRQ and transfer paths.
