# Research: sources/linux/drivers/i2c/busses/i2c-xiic.c

## Purpose
This file implements the Xilinx XIIC/AXI IIC platform controller. It supports interrupt-driven and atomic I2C transfers, dynamic and standard transfer modes, configurable timing registers, endian detection, runtime PM, and SMBus block-read handling.

## Important APIs and Data Structures
`struct xiic_i2c` is the main state object: device, MMIO base, completion, adapter, TX/RX message pointers, mutex, positions, endian mode, clock, state, dynamic-mode flags, quirks, runtime clock settings, atomic mode state, and spinlock. `xiic_algorithm` provides `.xfer`, `.xfer_atomic`, and functionality. `xiic_version_data` carries quirks such as broken dynamic reads. Timing uses `struct timing_regs` and `timing_reg_values`.

## Control Flow
Probe maps registers, gets IRQ, copies a template adapter, initializes locks, enables clock and runtime PM, reads `clock-frequency`, requests a threaded IRQ, detects endianness by resetting the TX FIFO, reinitializes hardware, and registers a numbered adapter. `xiic_xfer()` resumes runtime PM, calls `xiic_start_xfer()`, waits for completion, and returns message count or error. `xiic_start_xfer()` checks bus busy state, chooses dynamic mode unless a quirk, long read, or SMBus block read requires standard mode, reinitializes, and starts the first message. The IRQ handler services error, RX full, TX empty/half, and bus-not-busy events, then starts the next message or completes.

## Dependencies
The driver depends on platform resources, IRQ threading, clocks, runtime PM, MMIO access, I2C core, optional platform data, OF matching, completions, mutexes, spinlocks, and polling helpers.

## Integration Points
It binds to `xlnx,xps-iic-2.00.a` and `xlnx,axi-iic-2.1` through `module_platform_driver()`. It can instantiate platform-data supplied clients after adapter registration. Runtime PM hooks enable and disable the AXI clock.

## Risks
The state machine has multiple modes with different STOP/repeated-start semantics. Dynamic read is disabled for older IP versions and for reads over 255 bytes. SMBus block reads modify message flags and lengths during ISR processing. Atomic transfer bypasses interrupts and relies on polling plus a separate spinlock state path.

## Test and Build Signals
Build requires the Xilinx platform-data header and common I2C/platform/clock/PM infrastructure. Runtime tests should cover endian detection, standard and dynamic mode, repeated starts, long reads, SMBus block reads, zero-length writes, atomic transfers, runtime suspend/resume, arbitration loss, TX errors, and bus-busy recovery.
