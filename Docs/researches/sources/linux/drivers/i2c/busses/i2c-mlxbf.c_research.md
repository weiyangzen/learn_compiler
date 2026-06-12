# Research: sources/linux/drivers/i2c/busses/i2c-mlxbf.c

## Purpose
This file implements the Mellanox/NVIDIA BlueField SMBus/I2C controller driver. It provides SMBus master operations, limited I2C-style block operations, slave-mode callbacks, timing setup, shared-resource management, and ACPI-based platform binding for multiple BlueField generations.

## Important APIs/Data Structures
- `struct mlxbf_i2c_priv` is the per-controller state, including chip descriptor, adapter, resource mappings for timer/master/slave/cause/coalesce blocks, core frequency, bus ID, IRQ, slave table, and resource version.
- `struct mlxbf_i2c_chip_info` captures chip-generation differences, shared resources, PLL frequency callback, and register offsets for master byte counts and FSM.
- `struct mlxbf_i2c_resource` wraps MMIO resources and optional shared-resource locks.
- `struct mlxbf_i2c_smbus_request` and `struct mlxbf_i2c_smbus_operation` are the driver's internal transaction representation used by SMBus protocol helper functions.
- `struct mlxbf_i2c_timings` stores nanosecond-level timing parameters translated to controller ticks.
- `mlxbf_i2c_algo` provides `.smbus_xfer`, `.functionality`, `.reg_slave`, and `.unreg_slave`.

## Control Flow
Probe requires ACPI matching, reads the ACPI UID as the bus number, chooses chip-specific metadata, maps either a legacy combined SMBus resource or split timer/master/slave resources, maps master and slave cause resources, initializes the adapter, calculates the core PLL frequency or falls back to 400 MHz, configures BlueField-1 GPIO ownership when needed, programs SMBus timing registers, initializes slave state and interrupt coalescing, requests the shared IRQ, and registers a numbered adapter.

Master transfers enter `mlxbf_i2c_smbus_xfer()`, which converts Linux SMBus transaction types into one to three internal operations. `mlxbf_i2c_smbus_start_transaction()` acquires the gateway lock by polling the master gateway register, checks the master FSM is idle, writes the descriptor data in the hardware's big-endian descriptor format, enables write and/or read phases, polls status/cause bits, copies returned data from the descriptor, resets read FSM state, and clears the gateway to release the lock.

Slave registration programs one of 16 hardware address slots. Slave IRQ handling checks coalesced cause state, distinguishes read and write requests, reads the byte-count register, finds the registered `i2c_client`, and bridges hardware events into `i2c_slave_event()` write/read/stop callbacks. Send-side handling pre-fills up to 128 bytes in the slave descriptor and waits for the slave gateway busy-fall cause.

## Dependencies
- Linux ACPI, platform, MMIO, polling, mutex, IRQ, I2C, I2C slave, bitfield, and unit macros.
- BlueField ACPI IDs `MLNXBF03`, `MLNXBF23`, and `MLNXBF31`.
- Device properties `resource_version` and optional `clock-frequency`.
- Hardware gateway descriptor layout, cause/coalesce blocks, GPIO mux registers for BlueField-1, and core PLL registers.

## Integration Points
- Registers as numbered adapter `i2c<bus>` and supports hardware-monitor class devices.
- Exposes SMBus functionality through the I2C core and slave backend registration through `i2c_slave_event()`.
- Uses globally shared resource objects and locks for coalesce, core PLL, and GPIO regions that can be shared by multiple BlueField I2C controllers.
- The IRQ line is shared and probed with `IRQF_SHARED | IRQF_PROBE_SHARED`.

## Risks
- The driver returns all functionality bits including slave support; actual transfer coverage is SMBus-oriented rather than arbitrary `.xfer` I2C messages.
- Resource lifetime is complex because some generations use device-managed mappings while BlueField-1 shared coalesce uses manual `request_mem_region()` and `ioremap()`.
- Master gateway locking depends on reads of a register that have side effects; polling and unlock ordering are critical.
- Data descriptor helpers cast byte buffers to `u32 *`, so alignment assumptions and descriptor byte ordering matter.
- `mlxbf_i2c_reg_slave()` logs errors from `mlxbf_i2c_slave_enable()` but returns 0 unconditionally, which can hide registration failures from callers.
- Slave read handling always fills a full descriptor by repeatedly calling `I2C_SLAVE_READ_PROCESSED`, so backend behavior must tolerate the maximum transfer loop.

## Test/Build Signals
- Builds as GPL v2 platform driver `i2c-mlxbf` with explicit `module_init()` mutex setup and `module_exit()` cleanup.
- Probe error signals cover ACPI mismatch, missing resources, PLL/resource setup failures, master initialization failure, IRQ request failure, and adapter registration failure.
- Runtime master errors map hardware status/cause bits to `-EIO`, `-EAGAIN`, `-ETIMEDOUT`, `-EBUSY`, `-ENOBUFS`, or `-EOPNOTSUPP`.
- Meaningful tests include SMBus quick/byte/word/block/process-call operations, clock-frequency variants, legacy versus split resource layouts, concurrent controllers sharing resources, and slave callback read/write paths.
