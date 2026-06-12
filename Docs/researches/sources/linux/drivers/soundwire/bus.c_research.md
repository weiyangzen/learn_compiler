# Research: sources/linux/drivers/soundwire/bus.c

## Purpose
This file implements core SoundWire bus lifecycle, register I/O helpers, device-number assignment, slave status handling, alert processing, clock-stop orchestration, and BPT send entry points.

## Important APIs and Data Structures
- `sdw_bus_master_add()` and `sdw_bus_master_delete()` register and remove a SoundWire master bus.
- `sdw_transfer()`, `sdw_transfer_defer()`, `sdw_fill_msg()`, and the read/write helpers form the core register I/O API.
- `sdw_handle_slave_status()` is the central state machine for enumeration, attach, alert, and detach events.
- `sdw_bus_prep_clk_stop()`, `sdw_bus_clk_stop()`, and `sdw_bus_exit_clk_stop()` implement clock-stop coordination.
- `sdw_bpt_send_async()`, `sdw_bpt_wait()`, and `sdw_bpt_send_sync()` expose bulk protocol transfer entry points.
- Bus-level locks include `msg_lock` for transfers and `bus_lock` for slave list/device-number state.

## Control Flow
Master registration allocates a bus ID, adds the master device, validates master operations and parameter computation, initializes locks and lists, reads properties, initializes debugfs, reserves disallowed SoundWire device numbers, creates IRQ support, discovers slaves from ACPI or OF, and initializes bus timing from master properties.

Transfers are normalized through `sdw_fill_msg()`, which handles page addressing for extended registers. `sdw_transfer()` serializes access with `msg_lock`, invokes the master transfer callback with retry based on `err_threshold`, and converts SoundWire response codes to Linux errors. Read/write helpers add optional runtime PM references around the no-PM transfer functions.

Enumeration starts when status for device 0 reports attached. The bus reads device ID registers from enumeration address 0, matches them to known slave devices, assigns a nonzero device number by writing `SDW_SCP_DEVNUMBER`, and later initializes the slave after it reports attached on that new number.

Alert handling resumes the slave, reads SCP and DP interrupt registers, handles parity/bus clash/implementation-defined/SDCA cascaded interrupts, clears handled bits with retry, invokes nested IRQ or driver callbacks, and then releases the PM reference.

Clock-stop preparation calls slave driver callbacks, programs SCP system-control bits when simple clock stop is not enough, waits for prepare/deprepare completion, broadcasts clock stop, and later reverses the sequence.

## Dependencies
The file depends on SoundWire public headers, register definitions, ACPI/OF discovery helpers, IRQ-domain helpers, sysfs/debugfs local helpers, runtime PM, IDA allocation, completions, and master/slave driver callback structures.

## Integration Points
- Platform master drivers call `sdw_bus_master_add()` after filling `bus->ops`, `bus->port_ops`, and `bus->compute_params`.
- Slave codec drivers use exported `sdw_read()`, `sdw_write()`, `sdw_update()`, and bulk read/write helpers.
- Master interrupt handlers call `sdw_handle_slave_status()` with per-device status arrays.
- Clock-stop APIs are used by platform PM code such as AMD and Cadence managers.
- BPT APIs require master-specific `bpt_send_async` and `bpt_wait` callbacks.

## Risks
- `sdw_bus_master_add()` has intermediate error paths after ID and master-device allocation that do not visibly unwind every prior step in this file.
- `sdw_program_device_num()` ignores some enumeration errors in the higher-level status handler to keep processing other devices, which may leave difficult-to-debug partial states.
- Alert handling loops are bounded, but persistent interrupts can still generate repeated warnings and deferred work.
- Paging rules reject broadcast and enumeration device numbers for paged access; callers must pass a valid slave when required.
- Clock-stop error handling intentionally tolerates `-ENODATA` in some paths, so missing devices and communication faults can look similar.

## Test and Build Signals
- Build coverage requires the core SoundWire bus plus ACPI or OF slave discovery.
- Unit or integration tests should cover address paging boundaries, broadcast read/write, runtime-PM read/write helpers, enumeration with multiple devices on device 0, alert clearing retries, and clock-stop enter/exit.
- Master-driver testing should verify that `read_ping_status`, `xfer_msg`, and `compute_params` callbacks are present before registration.
