# Research: sources/linux/drivers/i2c/busses/i2c-octeon-core.c

## Purpose
`i2c-octeon-core.c` contains shared transfer, clocking, interrupt wait, high-level-controller, block-mode, low-level-controller, and bus recovery logic for Cavium/Marvell OCTEON and ThunderX TWSI I2C adapters. Frontend platform or PCI drivers provide resources and adapter registration.

## Important APIs/Data Structures
The file operates on `struct octeon_i2c` from `i2c-octeon-core.h`. Exported symbols are `octeon_i2c_isr()`, `octeon_i2c_xfer()`, `octeon_i2c_set_clock()`, `octeon_i2c_init_lowlevel()`, and `octeon_i2c_recovery_info`. Internal helpers implement IFLG waits, HLC waits, status translation, low-level START/STOP/read/write, HLC pure read/write, HLC composite read/write, HLC block composite read/write, and SCL recovery callbacks.

## Control Flow
The standard ISR disables interrupts via the frontend-provided callback and wakes the shared wait queue. Wait helpers either enable interrupts and wait for a condition or poll when broken IRQ mode is active; CN38xx broken IRQ detection can switch to polling dynamically.

`octeon_i2c_xfer()` chooses the fastest path when the target bus frequency is low-speed: HLC pure messages up to eight bytes, HLC write-then-read/write composites with one- or two-byte internal address, and block-mode composites up to 1024 bytes when block registers exist. Unsupported or high-speed cases fall back to low-level START, address, byte-by-byte read/write, and STOP. Status codes are mapped to Linux errno values, with arbitration loss returning `-EAGAIN`, NACK returning `-ENXIO`, and local-target/slave states returning `-EOPNOTSUPP`.

## Dependencies
The core depends on the header's CSR encodings and MMIO helpers, the I2C core, wait queues, PCI helpers for OcteonTX2 clock decisions, and generic SCL recovery. Frontends must initialize register offsets, base address, clocks/frequencies, interrupt callbacks, device pointer, and adapter timeout before calling core functions.

## Integration Points
This file is shared by at least the platform driver in `i2c-octeon-platdrv.c` and any PCI frontend using the same header. It exports an `i2c_bus_recovery_info` using TWSI interrupt-register SCL/SDA read and SCL override callbacks. The adapter algorithm is supplied by the frontend but calls `octeon_i2c_xfer()`.

## Risks
There are multiple controller modes with different status locations, so HLC/low-level transitions must keep `hlc_enabled` and `block_enabled` accurate. Broken IRQ fallback is hardware-revision sensitive. Block-mode FIFO handling uses byte-swapped 64-bit chunks and must preserve message lengths. `octeon_i2c_set_clock()` calls `to_pci_dev(i2c->dev)`, which assumes the device pointer is compatible with that check in contexts that use OcteonTX2 detection. Recovery toggles registers directly and can leave the bus unusable if prepare/unprepare sequencing changes.

## Test/Build Signals
Build the shared core with platform and PCI frontends. Runtime signals include successful low-level reset to `STAT_IDLE`, correct clock divisor programming, HLC transfers up to eight bytes, composite and block transfers, fallback byte transfers with `I2C_M_RECV_LEN`, arbitration/NACK/timeout error mapping, broken IRQ polling fallback, and successful generic SCL recovery.
