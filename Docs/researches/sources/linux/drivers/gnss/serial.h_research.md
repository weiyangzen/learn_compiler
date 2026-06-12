# Research: sources/linux/drivers/gnss/serial.h

## Purpose
- Declares the private GNSS serial helper interface used by serial GNSS receiver drivers.
- Defines the shared state, power-state enum, callback table, exported PM ops, and allocation/registration helpers.

## Important APIs/Data Structures
- `struct gnss_serial` contains the serdev pointer, GNSS device pointer, baud speed, optional ops, and flexible driver-private storage.
- `enum gnss_serial_pm_state` defines `OFF`, `ACTIVE`, and `STANDBY`.
- `struct gnss_serial_ops` currently exposes only `set_power()`.
- `gnss_serial_get_drvdata()` returns the embedded private storage.

## Control Flow
- This header has no executable flow.
- Vendor drivers include it, allocate helper state, set `gserial->ops`, and rely on `gnss_serial_pm_ops` to invoke their power callbacks.

## Dependencies
- Depends on termios speed definitions and PM operation declarations.
- Assumes users include the GNSS and serdev types through implementation files.

## Integration Points
- Provides the contract between `serial.c` and vendor drivers such as `mtk.c` and `ubx.c`.
- Lets vendor drivers attach small private structures without a second allocation.

## Risks
- The flexible `drvdata[]` area requires callers to request the right `data_size` in `gnss_serial_allocate()`.
- Adding callbacks or fields requires keeping all vendor drivers and `serial.c` synchronized.
- `set_power()` semantics are transport-level, so hardware-specific sequencing must be carefully encoded by providers.

## Test/Build Signals
- Compile coverage of `serial.c`, `mtk.c`, and `ubx.c` checks the header contract.
- Runtime behavior is visible through correct vendor power callbacks and stable private-data access.
